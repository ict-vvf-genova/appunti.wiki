
$ sudo apt install ldap-utils realmd sssd packagekit # realmd sssd-tools sssd libnss-sss libpam-sss adcli samba-common-bin

$ sudo realm -v discover ge.dipvvf.it
 * Resolving: _ldap._tcp.ge.dipvvf.it
 * Performing LDAP DSE lookup on: 192.168.1.21
 * Performing LDAP DSE lookup on: 192.168.1.22
 * Successfully discovered: ge.dipvvf.it
ge.dipvvf.it
  type: kerberos
  realm-name: GE.DIPVVF.IT
  domain-name: ge.dipvvf.it
  configured: no
  server-software: active-directory
  client-software: sssd
  required-package: sssd-tools
  required-package: sssd
  required-package: libnss-sss
  required-package: libpam-sss
  required-package: adcli
  required-package: samba-common-bin

$ sudo realm join -v ge.dipvvf.it -U nome.cognome@dipvvf.it  # AD admin user

/etc/krb5.conf
default_tgs_enctypes = aes256-cts-hmac-sha1-96 rc4-hmac des-cbc-crc des-cbc-md5
default_tkt_enctypes = aes256-cts-hmac-sha1-96 rc4-hmac des-cbc-crc des-cbc-md5
permitted_enctypes = aes256-cts-hmac-sha1-96 rc4-hmac des-cbc-crc des-cbc-md5