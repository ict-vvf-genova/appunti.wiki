## Rete

Ecco la configurazione da inserire all'istallazione:

* ip statico: `192.168.2.200`
* netmask: `255.255.0.0`
* gateway: `192.168.0.1`
* dns: `192.168.1.21, 192.168.1.22, 192.168.1.23`
* hostname: `apps`
* domain: `ge.dipvvf.it`

Questi dati possono anche essere inseriti nel file:

`/etc/network/interfaces`

così:

```
...
# The primary network interface
allow-hotplug enp2s0
iface enp2s0 inet static
        address 192.168.2.200/16
        gateway 192.168.0.1
        # dns-* options are implemented by the resolvconf package, if installed
        dns-nameservers 192.168.1.21 192.168.1.22 192.168.1.23
        dns-search ge.dipvvf.it
```

e poi riavviare la rete con:

`sudo systemctl restart networking`

Verifica anche che il file `/etc/hosts` sia corretto:

```
127.0.0.1       localhost
192.168.2.200   apps.ge.dipvvf.it       apps
```

Fonte: https://itslinuxfoss.com/set-up-static-ip-address-debian-12-linux/

## Configura indirizzo statico nel dns di rete locale

Collegati in RDP al server 192.168.2.21 (vfdc1) con utente amministratore locale.
Lancia l'applicazione di configurazione `Start > Administration Tools > DNS`.

Apri le tendine a sinistra e trova `ge.dipvvf.it`.
Click con il destro ed aggiungi un nuovo `A Record`:
inserisci `apps.ge.dipvvf.it` come `192.168.2.200`

## Accesso dai distaccamenti

L'accesso dai distaccamenti se l'ip della macchina è nattato dal CED di Roma.

## Server OpenSSH

Esegui:

```
$ sudo apt install openssh-server
$ sudo systemctl start ssh
$ sudo systemctl enable ssh
$ sudo systemctl status ssh
```

Verifica se necessario aprire la porta 22.

Fonte: https://linuxgenie.net/how-to-configure-and-enable-ssh-on-debian-12/

## Proxy system-wide su Debian 12

Leva autenticazione nel proxy Squid della rete locale per questo indirizzo ip.

Crea il file nella directory `/etc/profile.d`:

`$ sudo nano /etc/profile.d/proxy.sh`

Inserisci nello script l'indirizzo del proxy per tutti gli utenti:

```
export http_proxy="http://proxy.ge.dipvvf.it:3128/"
export https_proxy="http://proxy.ge.dipvvf.it:3128/"
export no_proxy="127.0.0.1,localhost,dipvvf.it,vigilfuoco.it"

export HTTP_PROXY=${http_proxy}
export HTTPS_PROXY=${https_proxy}
export NO_PROXY=${no_proxy}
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
```

Fonte: https://computingforgeeks.com/how-to-set-system-proxy-on-debian-linux/

Anche il comando curl ha bisogno del settaggio del proxy così:

```
$ curl --proxy $http_proxy ...
```

Anche il demone Docker ha bisogno del settaggio del proxy.

```
$ sudo mkdir -p /etc/systemd/system/docker.service.d
$ sudo nano /etc/systemd/system/docker.service.d/http-proxy.conf 
```

inserisci:

```
[Service]
Environment="HTTP_PROXY=http://proxy.ge.dipvvf.it:3128"
Environment="HTTPS_PROXY=http://proxy.ge.dipvvf.it:3128"
```

poi riavvia e verifica: 

```
$ sudo systemctl daemon-reload 
$ sudo systemctl restart docker 
$ sudo systemctl show --property=Environment docker
Environment=HTTP_PROXY=http://proxy.ge.dipvvf.it:3128 HTTPS_PROXY=http://proxy.ge.dipvvf.it:3128
```

Fonte: https://medium.com/@SrvZ/docker-proxy-and-my-struggles-a4fd6de21861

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

## Installa docker

Fonte: https://docs.docker.com/engine/install/debian/#install-using-the-repository

## Aggiungi utente di servizio

Oltre all'utente privilegiato già creato durante l'installazione,
crea l'utente di servizio per lanciare Grist senza privilegi:

`$ sudo adduser grist`

* username: `grist`
* password: `Mai falso, mai falso, mai falso e basta`

e consentigli di persistere oltre il logout:

```
$ loginctl show-user webuser | grep ^Linger  # Verifica prima
$ loginctl enable-linger webuser
$ loginctl show-user webuser | grep ^Linger  # Verifica dopo
```

Fonte: https://www.redhat.com/sysadmin/container-systemd-persist-reboot

Verifica in quali gruppi è inserito:
`$ groups grist`

## Aggiungere un utente a sudo

Se occorre, aggiungi un utente al gruppo `sudo`:

```
$ su -
$ usermod -aG sudo egissi
```

E verifica che sia stato effettivamente inserito:

`$ groups egissi`

Non aggiungere l'utente di servizio che deve rimanere normale.

Fonte: https://itslinuxfoss.com/add-delete-users-debian-12/

## Installa `podman`, gestore contenitori

Esegui:

`$ sudo apt install podman`

## Consenti l'apertura di porta 80 a processi non privilegiati

Aggiungi:

`net.ipv4.ip_unprivileged_port_start=80`

al file `/etc/sysctl.conf`

## Lancia container senza privilegi al boot

Avvia il container con lo script `run.sh` nel luogo dove vuoi tenere i dati e le configurazioni (`/home/grist`).
Verifica che funzioni correttamente.

Genera il systemd service unit, con il container acceso, e muovilo nella posizione giusta:

```
$ podman generate systemd --new --files --name grist
$ ls
container-grist.service

$ mkdir -p ~/.config/systemd/user/
$ mv container-grist.service ~/.config/systemd/user/
$ ls ~/.config/systemd/user/
container-grist.service

$ systemctl --user daemon-reload
```

Ora ferma il container uccidendo lo script `run.sh`.

Avvia l'unità systemd a nome dell'utente di servizio:

```
$ systemctl --user start container-grist.service
$ systemctl --user status container-grist.service
● container-grist.service - Podman container-grist.service
```

e verifica che funziona.

Se funziona, conferma l'unità per il reboot:
```
$ systemctl --user enable container-grist.service
Created symlink
```

Riavvia e verifica che funzioni con:
```
$ systemctl --user is-active container-grist.service
active

$ systemctl --user is-enabled container-grist.service
enabled
```

Se vuoi fermarlo e verificare:
```
$ systemctl --user stop container-grist.service
$ podman ps  # per verificare
```

Se vuoi disabilitarlo:
```
$ systemctl --user disable container-httpd.service
Removed
```

## NPM Registry

Il registry ufficiale sembra bloccato dal proxy.
C'è un mirror da configurare così:

`$ npm config set registry https://registry.npmmirror.com/`

Ecco la configurazione finale in ~/.npmrc:
```
proxy=http://proxy.ge.dipvvf.it:3128/
https-proxy=http://proxy.ge.dipvvf.it:3128/
http-proxy=http://proxy.ge.dipvvf.it:3128/
registry=https://registry.npmmirror.com/
```