I spent WAY too long dealing with this so here are a list of commands to use if
I need to add a new path

From host:

```
zfs list
ls -lan
pct config 101
cat /etc/pve/101.conf
```

From container:

```
id Ba11isticReaper
ls -lan /srv/media /tank/ai-workspace

chown -R 1000:1000 /tank/ai-workspace #changes ownership so you can use it from Finder
testparm -s #make sure config will allow boot
```
