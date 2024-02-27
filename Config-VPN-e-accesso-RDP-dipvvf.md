## Avvia VPN

### Da console

Accendi il collegamento VPN tramite:

`$ sudo openfortivpn -c /etc/openfortivpn/config`

con il file di configurazione `/etc/openfortivpn/config` così:

```
host = vpnext.dipvvf.it
port = 443
username = nome.cognome@dipvvf.it
password = password di dominio dipvvf.it
```

### Da network manager

TODO

## Accedi a server RDP

L'accesso al server RDP avviene agli indirizzi:

```
rdp2.ge.dipvvf.it
10.11.13.26
192.168.2.26
```

Le credenziali sono quelle del dominio locale (es. `nome.cognome`).
