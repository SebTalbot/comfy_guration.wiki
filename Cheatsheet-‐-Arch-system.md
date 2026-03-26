## Basic Arch Maintenance
Snapshot manager: `timeshift`

Systemd failed services logs
```fish
systemctl --failed
```

System logs
```fish
journalctl -p 3 -xb
```

Update packages, must look at arch's [homepage](https://archlinux.org/) and [forum](https://bbs.archlinux.org/) to be safer.
```fish
paru -Syu
```

Clear package manager cache
```fish
paru -Sc
```

Remove unneeded dependencies
```fish
paru -c
```

Package information
```fish
paru -Qi
```

Should look into these folders are needlessly too big
```fish
~/.cache
~/.config
/var/log/journal
```

## Pacman

Update keys (usefull if corrupted)
```fish
pacman -Sy archlinux-keyring
```

List orphan packages
```
pacman -Qtdq
```

Remove package
```fish
pacman -Rns
```

Output package list
```fish
pacman -Qqen > pkglist.txt
```

Install from a package list
```fish
pacman -S - < pkglist.txt
```

## Other / To be sorted

Disk usage
```fish
du -sh
```

System timer jobs
```fish
systemctl list-timers
```

Output keyboard event
```fish
xev -event keyboard
```
