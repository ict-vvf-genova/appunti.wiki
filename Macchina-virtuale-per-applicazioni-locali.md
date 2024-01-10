## Rete

ip statico: 192.168.2.84

netmask: 255.255.0.0

gateway: 192.168.0.1

dns: 192.168.1.21, 192.168.1.22, 192.168.1.23

hostname: apps

domain: ge.dipvvf.it

## Utente

username: grist

password: Mai falso, mai falso, mai falso e basta

## Auto aggiornamento di sicurezza

Installa i pacchetti occorrenti:

`$ sudo apt install unattended-upgrades apt-config-auto-update`

Verifica l'abilitazione del servizio automatico:

```
$ sudo systemctl enable unattended-upgrades
$ sudo systemctl start unattended-upgrades
$ sudo systemctl status unattended-upgrades.service
```

ed avvia l'aggiornamento automatico con:

`$ sudo dpkg-reconfigure -plow unattended-upgrades`

che crea il file `/etc/apt/apt.conf.d/20auto-upgrades`.

Quando il sistema si aggiorna automaticamente, registra l'attività nella directory
`/var/log/unattended-upgrades/`.

Fonti:
* https://www.linuxcapable.com/how-to-configure-unattended-upgrades-on-debian-linux/
* https://wiki.debian.org/UnattendedUpgrades#Modifying_download_and_upgrade_schedules_.28on_systemd.29

## Proxy system-wide su Debian 12

Leva autenticazione nel proxy Squid della rete locale per questo indirizzo ip.

Crea il file nella directory `/etc/profile.d`:

`$ sudo nano /etc/profile.d/proxy.sh`

Inserisci nello script l'indirizzo del proxy per tutti gli utenti:

```
export http_proxy="http://proxy.ge.dipvvf.it:3128/"
export https_proxy="http://proxy.ge.dipvvf.it:3128/"
export ftp_proxy="http://proxy.ge.dipvvf.it:3128/"
export no_proxy="127.0.0.1,localhost,*.dipvvf.it,*.vigilfuoco.it"

export HTTP_PROXY="http://proxy.ge.dipvvf.it:3128/"
export HTTPS_PROXY="http://proxy.ge.dipvvf.it:3128/"
export FTP_PROXY="http://proxy.ge.dipvvf.it:3128/"
export NO_PROXY="127.0.0.1,localhost,*.dipvvf.it,*.vigilfuoco.it"
```

Aggiungi il permesso di esecuzione allo script:

`$ sudo chmod +x /etc/profile.d/proxy.sh`

Al login dell'utente il proxy viene settato, non c'è bisogno di settarlo anche nella GUI.

Verifica che il proxy sia configurato da console:

```
$ env | grep -i proxy
```

Anche il gestore dei pacchetti APT ha bisogno di settare il proxy.
Esegui da console:

`$ sudo nano /etc/apt/apt.conf`

e inserisci:

```
Acquire::http::proxy "http://proxy.ge.dipvvf.it:3128/";
Acquire::https::proxy "http://proxy.ge.dipvvf.it:3128/";
Acquire::ftp::proxy "ftp://proxy.ge.dipvvf.it:3128/";
```

Fonte: https://computingforgeeks.com/how-to-set-system-proxy-on-debian-linux/

## Installa RDP su Debian 12

> :information_source: RDP login sarà integrato in Gnome dalla prossima release

Collegati in ssh alla macchina virtuale ed esegui:

`$ sudo apt install xrdp`

Fonte: https://itslinuxfoss.com/install-xrdp-server-remote-desktop-debian-12/

## Aggiungi utente

Aggiungi l'utente `grist`:

`$ sudo adduser grist`

Verifica in quali gruppi è inserito:
`$ groups grist`

Se occorre, aggiungilo al gruppo `sudo`:

```
$ su -
$ usermod -aG sudo grist
```

E verifica che sia stato effettivamente inserito:

`$ groups grist`

Fonte: https://itslinuxfoss.com/add-delete-users-debian-12/