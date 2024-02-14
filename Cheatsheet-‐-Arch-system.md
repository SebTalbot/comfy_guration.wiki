## Basic Arch Maintenance

Systemd failed services logs

`systemctl --failed`

System logs

`journalctl -p 3 -xb`

Update packages, must look at arch's [homepage](https://archlinux.org/) and [forum](https://bbs.archlinux.org/) to be safer.

`paru -Syu`

Clear package manager cache

`paru -Sc`

Remove unneeded dependencies

`paru -c`

Should look into these folders are needlessly too big
```
~/.cache
~/.config
/var/log/journal
```

## Pacman

List orphan packages

`pacman -Qtdq`

Remove package

`pacman -Rns`

## Other / To be sorted

Disk usage

`du -sh`