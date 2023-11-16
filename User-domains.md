# Uninstall and reinstall

Access the leader node:
```
ssh root@dn1.leader.cluster0.gs.nethserver.net
```

Uninstall the current NS8 version (all data will be lost):
```
bash /var/lib/nethserver/node/uninstall.sh
```

Now [install a testing release](https://nethserver.github.io/ns8-core/quickstart/#core-install-custom-images) (RC2):
```
curl https://raw.githubusercontent.com/NethServer/ns8-core/main/core/install.sh > install.sh
TESTING=1 bash install.sh ghcr.io/nethserver/core:2.2.0-rc.1
```

Then, initialize the leader node (quick and dirty from command line):
```
create-cluster dn1.leader.cluster0.gs.nethserver.net:55820 10.5.4.0/24 Nethesis,1234
```

Access the web interface and login with default credentials:
- user: admin
- password: Nethesis,1234

Accesst to Software Center 
![image](https://github.com/NethServer/ns8-docs/assets/804596/16b765d3-6961-48b5-92f1-68eeb2af1dc7)

TODO: enable testing repository

## Samba AD
Account provider Samba e File Server

- Creare share, permessi
- Ispezionare una share con smbclient
- Lista utenti con smbtool

## OpenLDAP
Account provider OpenLDAP

- `ldapsearch`
- Policy Password
- Portale utente
- Gruppo Domain Admins (OpenLDAP RW, Samba GPO, Admin portale utenti)

Interrogazione

- quanti Samba per nodo?
- quanti OpenLDAP per nodo?
- quali IP avranno i provider? Caso Samba, caso OpenLDAP

Q&A