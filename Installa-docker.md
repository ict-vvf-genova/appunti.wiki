Installa:

`$ sudo apt install docker-compose`

poi verifica con:

`$ docker-compose version`

Poi setta il proxy:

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