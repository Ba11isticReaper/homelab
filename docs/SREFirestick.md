Fire TV Stick Hardening Runbook

From factory-reset "Welcome to FireOS" to a debloated, DNS-filtered, monitored Fire TV Stick. 
Written from a working session on a Fire TV stick on a network with Pi-hole at IP. 
Replace bracketed values with your own.

TL:DR


Developer mode: About > Fire TV > Click 7 times

To Connect
```
adb connect <firestick-ip>:5555
```
If "No route to host" issue:
```
adb disconnect
adb kill-server
```
List:
```
adb devices
adb shell ps -A
PIDs:
adb shell ps -A | grep -i <keyword>
```
List Focusing:
```
Telemetry: adb shell ps -A | grep -iE 'acr|metrics|adep|usagestats|logan|perfc|deeplink'
Amazon Core: adb shell ps -A | grep -i 'amazon'
Android System Floor: adb shell ps -A | grep -iE 'system_server|zygote|surfaceflinger|servicemanager|logd'
Alexa Voice: adb shell ps -A | grep -iE 'alexa|ivona'
Discover / Casting: adb shell ps -A | grep -iE 'dial|whisper|cast|fling'
Media Playback: adb shell ps -A | grep -iE 'jellyfin|media|exoplayer|codec'
```

Kill Single Target:
```
adb shell pidof <package>        # get its PID
adb shell kill <pid>             # terminate it
```
Semi-kill
```
Prefered: adb shell pm uninstall --user 0 <package>
If error: adb shell pm disable-user --user 0 <package>
```
Batch kill:
```
for p in <package1> <package2> <package3>; do
  echo "== $p"
  adb shell pm uninstall --user 0 $p || adb shell pm disable-user --user 0 $p
done
```

Prerequisites

    Pi-hole running and reachable from the LAN (verify with nslookup amazon.com <pihole-ip> from any device)
    A Mac/PC with adb installed (brew install android-platform-tools on macOS)
    An unused IP address in your subnet, outside the router's DHCP pool
    SSH access to the Pi-hole host (for monitoring phase)

Phase 0 — FireOS Welcome Setup

    Power on, select language, connect to Wi-Fi (use DHCP for now — static comes later).
    Sign into your Amazon account when prompted. Skipping is possible, but the Appstore requires it, 
    and you need the Appstore to install Jellyfin and receive app updates.
    
    Accept nothing you don't have to; decline everything offered.
    Skip nothing mandatory, then go straight to the settings sweep:

Settings sweep (do these all):

    Settings → Preferences → Data Monitoring → Off (it doubles as a data collector)
    Settings → Preferences → Privacy Settings → Interest-Based Ads → Off
    Settings → Notifications → Featured Content & Notifications → Off
    Settings → Preferences → Featured Content → Allow Video/Audio Autoplay → Off
    Set timezone manually if it was auto-detected wrong

Phase 1 — Static IP with Pi-hole DNS

    THE BIG LESSON: static config is PER-SSID. A config built for one network silently breaks on another. 
    Values are never transferable between SSIDs — observe, don't recall.

1.1 Collect the network's real parameters

Connect any other device (phone/Mac) to the same SSID the stick will use, leave it on DHCP, and read what it got:

# macOS
ipconfig getifaddr en0            # your IP → learn the subnet
netstat -rn | grep default         # gateway

# Linux / pi-hole host
ip route | grep default            # "default via X.X.X.X" → gateway
ip -4 addr show                    # ".../24" suffix → prefix length

You need: gateway IP, prefix length (usually 24), and the subnet (usually 192.168.1.x). 
If this differs from another SSID in the house, that's not a bug — each SSID gets its own config.
1.2 Configure the stick

Settings → Network → (forget the network if already joined) → join SSID →
Field	Value
IP address	Fresh, unused, high-range address in the subnet (e.g. 192.168.x.x) — do not reuse the address used on any other SSID
Gateway	Observed gateway (e.g. 192.168.x.x) — must be same subnet as the IP above
Prefix length	Observed prefix (usually 24)
DNS 1	Pi-hole (e.g. 192.168.x.x)
DNS 2	Pi-hole again, or leave blank; if the device misbehaves, retry with the Pi-hole in both fields

Rules the stick enforces silently: IP/gateway must be same subnet, prefix must match, all fields must be filled. 
Wrong combinations are accepted at the Wi-Fi layer, then fail as "connected, no internet."
1.3 Verify (three independent views)

View 1 (the stick):    Settings → Network → highlight SSID → press ▶ (Play/Pause)
                        Check IP, Gateway, DNS 1 in actual use. This screen is TRUTH.
                        Intentions and dashboards are hearsay.
View 2 (Pi-hole):       Query Log → filter by the stick's IP → activity within a minute
View 3 (packets, shell): sudo tcpdump -nn -q -i eth0 src host <firestick-ip> and port 53 -c 10
                        Ten lines = ten DNS queries reaching Pi-hole

Trigger visible proof: open an app or browse the home screen while watching the log.

    IPv6 note: if the router advertises IPv6, the stick may prefer IPv6 DNS from the router and ignore your IPv4 entry. 
    Check the ▶ status screen for v6 addresses; if present, consider disabling IPv6 on the router or matching its v6 DNS.

1.4 Rename the client in Pi-hole (optional but do it)

Group Management → Clients → Add → IP + name (e.g. firestick-livingroom). Optionally assign a group so its blocklist differs from the household.
Phase 2 — Enable ADB

    Settings → My Fire TV → About → (click the device name/serial ~7 times) if Developer Options is hidden, 
    then Developer Options → Network Debugging → On.
    Note the stick's IP (should be the static one you set).
    From your computer:

adb connect <firestick-ip>:5555
adb shell pm list packages | sort          # full inventory; save it:
adb shell pm list packages | sort > firestick-packages-$(date +%Y%m%d).txt

Keep that inventory file — it is your baseline for every future change.
Phase 3 — Debloat
3.1 The method (always the same)

Fire TV protects many system packages. The universal loop is try uninstall, fall back to disable:

# single package:
adb shell pm uninstall --user 0 <package> \
  || adb shell pm disable-user --user 0 <package>

# batch (echo gives you a scorecard):
for p in <pkg1> <pkg2> <pkg3>; do
  echo "== $p"
  adb shell pm uninstall --user 0 $p \
    || adb shell pm disable-user --user 0 $p
done

Failure modes you will see:

    Failure [DELETE_FAILED_INTERNAL_ERROR] → package is protected; the fallback (disable-user) is your move. Protected ≠ lost cause.
    Failure [not installed for 0] → package name doesn't exist on this device; check the dump. 
    (Session example: com.amazon.acr never existed; only com.amazon.tv.acr did.)
    Success → gone. Note: a later OTA can restore uninstalled packages.

Work in small batches, then reboot (adb reboot) and test playback + navigation before the next batch. Factory reset restores everything — that's your escape hatch, always.
3.2 Target list — Amazon telemetry/ads (verified on a 2024 stick)

Known-disabled successfully on the reference device (expect protected → disable):

com.amazon.tv.acr              ← Automatic Content Recognition; THE big one
com.amazon.hybridadidservice   ← advertising ID service
com.amazon.dp.logger           ┐
com.amazon.client.metrics.api  │
com.amazon.perfc               │ the metrics/logging farm
com.amazon.wirelessmetrics.service │
com.amazon.tv.fw.metrics       │
com.amazon.logan               ┘

Locked on the reference device (refused uninstall AND disable — these are the network-phase watchlist):

com.amazon.ftvads.deeplinking
com.amazon.adep
com.amazon.client.metrics
com.amazon.device.metrics
com.amazon.perfcollection
com.fireos.usagestats.proxy
com.amazon.avls.experience

Package protection varies by firmware — run the loop on ALL of the above; your batch's scorecard decides 
which list each entry belongs on for your device.

Also acceptable to remove: stock third-party apps you never use (Tubi, Hulu, HBO, CBS, Peacock, Disney+, 
Adult Swim, Turner, NFL, Apple TV app, Amazon shopping/shoptv, gamehub, tutorials, release notes). 
These are normal apps — they uninstall cleanly. Keep everything you actually use; this runbook's philosophy is kill telemetry, not your stuff.
3.3 DO NOT TOUCH (breakage)

com.amazon.tv.launcher, com.android.systemui, com.android.settings,
com.amazon.fireinputdevices     ← UI/input = unusable device
com.amazon.venezia              ← Appstore; kills Jellyfin installs/updates
com.amazon.dcp, com.amazon.identity.auth.device.authorization  ← account/auth
com.amazon.device.software.ota* ← updates = security patches; throttling OTAs
                                 happens at the DNS layer instead
anything with providers/dummy/cts/fw/ext in the name  ← system plumbing
com.amazon.dialservice, whisperplay/whisperlink/whisperjoin family  ← casting &
                                 discovery; leave alone during setup, disable later
                                 only after monitoring has a clean baseline
com.mediatek.tvinput            ← HDMI input, if your model has it

Alexa/TTS packages (com.amazon.alexa.*, com.ivona.*) break voice — remove only if you don't use voice at all.
3.4 Verify the debloat

adb shell pm list packages -d                 # disabled list
adb shell dumpsys package <pkg> | grep -i enabled
# enabled=3 → disabled-by-user (good). enabled=0 → running. Audit trail:
# "lastDisabledCaller: shell:1000" = your adb session did it.
adb shell ps -A | grep -i <keyword>            # empty = no live process

Confirm what's gone vs. locked:

for p in <every package you attempted>; do
  if adb shell pm list packages | grep -q "$p"; then
    echo "$p: ALIVE (locked)"
  else
    echo "$p: GONE (uninstalled)"
  fi
done

Reboot, then re-run pm list packages -d. A disable that survives a reboot is persistent; any that vanish, re-do. Three views that agree (package state, no live process, no network chatter) = actually dead.
Phase 4 — Network Baseline & Monitoring

Concepts worth memorizing:

    ARP / "who-has" = Layer 2 neighbor lookup. Trapped on the LAN; routers never forward it.
    mDNS (224.0.0.251:5353) = link-local multicast discovery, TTL 1, dies at the gateway.
    Both are noise, not exfiltration. Expected idle traffic = ARP discovery + mDNS + DNS to Pi-hole. 
    Sleeping sticks are still networked (power button = sleep, not off); unplug for a true zero-traffic baseline.
    Private IPs (192.168.x, 10.x, 172.16–31.x) give NXDOMAIN on host and blank whois — that's normal. 
    Identify LAN devices via the router's client list or arp -a / ip neigh. For public IPs use whois <ip> | grep -iE 'OrgName|NetName'.

4.1 Idle capture (30–60 min, stick on, untouched)

On the Pi-hole host (sudo apt install tcpdump once):

sudo tcpdump -nn -q -i eth0 src host <firestick-ip> -c 2000 | tee idle-$(date +%H%M).txt

4.2 Playback capture (10–15 min of Jellyfin)

sudo tcpdump -nn -q -i eth0 src host <firestick-ip> -c 2000 | tee playback-$(date +%H%M).txt

Diff the two. Rank destinations:

grep -oE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' <capture> | sort | uniq -c | sort -rn | head -20

Classification rules:

    Both windows, high count → ambient chatter / telemetry
    Idle only → background service, block candidate
    Playback only → functional (CDN, streaming), likely keep
    Recurring idle-time destinations owned by Amazon/AWS = your locked packages phoning home → 
    blacklist the domain in Pi-hole (Domain Management), watch for breakage, revert if something breaks. Iterate.

4.3 Exfiltration watch (traffic leaving the LAN)

sudo tcpdump -nn -q -i eth0 src host <firestick-ip> \
  and not dst net 192.168.0.0/16 \
  and not dst net 10.0.0.0/8 \
  and not dst net 172.16.0.0/12 \
  and not dst net 224.0.0.0/4 \
  and not dst net 255.255.255.255 \
  | tee leaves-the-house.txt

Every line here has an Internet destination. Anything sustained here during idle = the locked telemetry packages. 
Their domains go on the blacklist.
4.4 Who-is-it-probing watch (optional)

cat > allowlist.txt <<EOF
192.168.x.x (gateway
192.168.x.x (pihole)
<jellyfin-ip>
<echo-ips>
EOF

sudo tcpdump -l -n -i eth0 arp and src host <firestick-ip> \
  | grep --line-buffered who-has \
  | awk '{print $4}' | sort -u \
  | grep -v -F -f allowlist.txt

Silence = stick only probes known devices. Printed lines = new targets to identify. 
Leave the discovery packages enabled while you're learning the stick's habits; 
disable (dialservice, whisperplay.*) only after days of clean baseline.
Phase 5 — Maintenance Ritual

After every Fire TV system update (OTA):

adb connect <firestick-ip>:5555
adb shell pm list packages -d      # all your disables still listed?
adb shell pm list packages | wc -l # package count spike = OTA restored bloatware

Re-run the debloat loop for anything resurrected. Also spot-check Settings after updates — Amazon 
occasionally flips Data Monitoring / ad toggles back on.

Quarterly: skim leaves-the-house.txt from a fresh capture; confirm no new sustained idle destinations. 
Skim Pi-hole Query Log for the stick for new recurring domains.
Appendix — Command Cheat Sheet

# --- adb ---
adb connect <ip>:5555
adb shell pm list packages | sort > inventory.txt
adb shell pm uninstall --user 0 <pkg>          # preferred, reversible via factory reset
adb shell pm disable-user --user 0 <pkg>        # fallback when uninstall is blocked
adb shell pm enable <pkg>                      # undo a disable
adb shell pm list packages -d                  # what's disabled
adb shell dumpsys package <pkg> | grep -i enabled   # enabled=3 = disabled-by-user
adb shell ps -A | grep -i <kw>                  # is anything running?
adb reboot

# --- tcpdump (on pi-hole host) ---
sudo tcpdump -nn -q -i eth0 src host <ip>                  # all traffic from device
sudo tcpdump -nn -q -i eth0 src host <ip> and port 53 -c 10   # DNS check
sudo tcpdump -nn -e -i eth0 arp                           # ARP w/ MAC addresses
# | tee file.txt = watch live AND save;  > file = save only;  >> file = append
# -c 2000 = self-stopping capture;  -A = ASCII payload dump (hunt for TLS SNI names)

# --- identification ---
host <public-ip>                                  # reverse DNS (often NXDOMAIN for CDN)
whois <public-ip> | grep -iE 'OrgName|NetName'    # reliable ownership for public IPs
arp -a | grep <ip>                                # macOS LAN device lookup
ip neigh | grep <ip>                              # Linux LAN device lookup
nslookup <domain> <pihole-ip>                     # "is pihole resolving?"

# --- output routing memory aid ---
cmd > file      # pour output into file (replaces)
cmd >> file     # pour more in (appends)
cmd | tee file  # T-fitting: screen AND file
> file-$(date +%H%M).txt   # timestamped filename

Appendix — Lessons Learned (from the original session)

    Static configs are per-SSID. An SSID is its own network with its own parameters. 
    Observe them with a DHCP device; never carry values across.
    
    The ▶ network status screen is ground truth. "It connected" proves nothing; 
    DNS-path proves nothing; the status screen + Pi-hole log + packet capture agreeing = proof.
    
    Protected packages fall to pm disable-user. When uninstall refuses, disable sticks.
    host/whois are public-IP tools. Blank/NXDOMAIN on LAN addresses is expected, not a failure.
    
    macOS ≠ Linux. Mac has no ip command — use arp -a, ipconfig getifaddr en0. Heavy forensics belong 
    on the Pi-hole host (it sees the traffic anyway).
    
    A disabled package is proven dead by three views: package DB (enabled=3), no live process, no network chatter. 
    Any single view can be fooled; agreement can't.
    
    Fire TV has no off. Power button = sleep, Wi-Fi stays up. Unplug for baselines.
    
    Endgame for locked packages: collect-into-a-buffer-nobody-can-read. Block their domains in Pi-hole; 
    monitor leaves-the-house for stragglers. Optional upgrade path: VLAN-segment IoT devices behind a 
    pfSense/OPNsense VM for firewall-level rules.



    
