## Connect to the wifi before archinstall

Start iwd:
- $ `iwctl`

Find your device:
- [iwd]# `device list`

Scan and list available networks:
- [iwd]# `station {{device}} scan`
- [iwd]# `station {{device}} get-networks`

Connect to the network:
- [iwd]# `station {{device}} connect {{network name}}`

## Archinstall

Additional packages: `neovim` `git` `curl`

## Connect to wifi post archinstall (network manager)

- $ `nmcli device wifi connect {{network name}} password {{password}}`

## placeholde

pacman color
`sudo nvim /etm/pacman.conf` and uncomment `Color`

## Install minimal script

- $ `curl https://raw.githubusercontent.com/SebTalbot/comfy_guration/master/installer/common_pkglist > pkglist.txt`
