**Had a Samba connection issue so documenting**

*If Samba fails to connect, use commands to diagnose:*

Step 1: Is port 445 reachable?

```
nc -vz <CT101-LAN-IP> 445
nc -vz <CT101-LAN-IP> 139
```

Step 2: Is smbd alive in the container? Check on PVE host

```
pct exec 101 -- systemctl status smbd
pct exec 101 -- ss -tlnp | grep -E '445|139'
```
Look for listening, there should be two

Step 2a: if dead, run:
```
pct exec 101 -- systemctl restart smbd nmbd
pct exec 101 -- journalctl -u smbd -n 30 --no-pager
```

Step 2b: Is it pointing the right place?
```
pct exec 101 -- testparm -s
```

Step 3: If ports are behaving, three sub options:
  1a) Check Samba's password database

```
pct exec 101 -- smbpasswd -a <youruser>
```
   1b) Can't remember how to check users?
```
pct exec 101 -- pdbedit -L
pct exec 101 -- pdbedit -L -v
pct exec 101 -- getent passwd | grep -v nologin
```
   1c) Need to create a user?
```
pct exec 101 -- smbpasswd -a <youruser>
```

  2a) Server is fine? Probably your Mac:
```
#eject stuck mounts in Finder first (⌘K → eject anything with the server's name)
#then clear saved credentials if the saved one is wrong:
#Keychain Access → search "smb" → delete stale entries for that server

#kill any lingering SMB session processes
sudo pkill -f netfs    2>/dev/null
sudo pkill -f smbfs    2>/dev/null
```

  2b) ⌘K is funky. Last time I tried it it allowed me to reauth
  Did it get me to FILES? Not by name, but by address, and it still works


  2c) Want to check mounts just in case?
```
mount | grep smb
```

**Any of that not work? Enjoy Reddit (sorry future me)**


