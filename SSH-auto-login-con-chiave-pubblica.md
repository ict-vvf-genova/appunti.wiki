Se non disponibile, crea la chiave ssh:

```
$ ssh-keygen
Generating public/private rsa key pair.
Enter file in which to save the key (/home/username/.ssh/id_rsa):
```

Copia la chiave sul server:

`$ ssh-copy-id user@serverB_IP`

Poi verifica:

`$ ssh user@serverB_IP`

Fonte: https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server