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

Additional packages: `neovim` `git` 
