# Uninstall and reinstall

Access the leader:
```
ssh root@dn1.leader.cluster0.gs.nethserver.net
```

Uninstall the current NS8 version (all data will be lost):
```
XXX
```

Now [install a custom image](https://nethserver.github.io/ns8-core/quickstart/#core-install-custom-images) (RC2):
```
curl https://raw.githubusercontent.com/NethServer/ns8-core/main/core/install.sh > install.sh
TESTING=1 bash install.sh ghcr.io/nethserver/core:2.2.0-rc.1
```

[Uninstall & Reinstall RC]

Installazione RC con Repo testing

- comando speciale di installazione

Account provider Samba e File Server

- Creare share, permessi
- Ispezionare una share con smbclient
- Lista utenti con smbtool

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