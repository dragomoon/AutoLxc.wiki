LXC (linuxcontainers.org) est un logiciel de création d’environnement neutre virtuelle, soit non influençable par des distributions ou fournisseurs.

Tuto : 
`aptitude install lxc`
`lxc-create -n monContainer -t debian -- -r jessie`
`lxc-start -n monContainer`