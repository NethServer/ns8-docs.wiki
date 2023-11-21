# Uninstall and reinstall

Access the leader node:
```
ssh root@dn1.leader.cluster0.gs.nethserver.net
```

Uninstall the current NS8 version (all data will be lost):
```
bash /var/lib/nethserver/node/uninstall.sh
```

:hammer_and_wrench: Now [install a testing release](https://nethserver.github.io/ns8-core/quickstart/#core-install-custom-images) (RC2):
```
curl https://raw.githubusercontent.com/NethServer/ns8-core/main/core/install.sh > install.sh
TESTING=1 bash install.sh ghcr.io/nethserver/core:2.2.0-rc.1
```

Then, initialize the leader node (quick and dirty from command line):
```
create-cluster dn1.leader.cluster0.gs.nethserver.net:55820 10.5.4.0/24 Nethesis,1234
```

Access the web interface and login with default credentials:
- user: `admin`
- password: `Nethesis,1234`

Access the Software Center, and click `Core Apps` to verify that you installed the testing releases of core module.
![image](https://github.com/NethServer/ns8-docs/assets/804596/16b765d3-6961-48b5-92f1-68eeb2af1dc7)
![image](https://github.com/NethServer/ns8-docs/assets/804596/5069db72-a217-483e-8c5f-2b587f02c96f)

Click on [`Software repositories`](https://ns8.nethserver.org/en/latest/modules.html#software-repositories), make sure testing is enabled on the main repository:
![image](https://github.com/NethServer/ns8-docs/assets/804596/c21b9c8c-2cad-466d-901d-b5e0666bf680)

:hammer_and_wrench:  The main repository is hosted on a CDN, it's automatically update from [this repo](https://github.com/NethServer/ns8-repomd/)

# Samba AD

[Samba 4 Active Directory](https://ns8.nethserver.org/en/latest/user_domains.html#active-directory) module can be installed only **once** per node.

To install it, access the `Domains and users page`, then click on `Create domain`:
![image](https://github.com/NethServer/ns8-docs/assets/804596/d2f81e41-560b-4d77-86ba-a09832f1dd07)

Select `Internal` and click `Next`
![image](https://github.com/NethServer/ns8-docs/assets/804596/9f1f5f7b-9569-4852-bc5d-edf52540dbb4)

Next select `Samba`:
![image](https://github.com/NethServer/ns8-docs/assets/804596/135d19d6-0021-464f-ba37-35f07d627359)

You can now provision the domain:
![image](https://github.com/NethServer/ns8-docs/assets/804596/20bcdadf-ca58-4a86-9cf5-2c5e4f55ff0a)

Remember to follow the [naming conventions](https://ns8.nethserver.org/en/latest/user_domains.html#dns-and-ad-domain)!

:tipping_hand_man: NS8 can have as many network interfaces as you want!

You can [manage the users from the UI](https://ns8.nethserver.org/en/latest/user_domains.html#user-and-groups), but let's see how to do it by using command line.

:hammer_and_wrench: List the configured users using `samba-tool`
```
runagent -m samba1 /bin/bash
podman exec -ti samba-dc samba-tool user list

krbtgt
ldapservice
Guest
Administrator
```

## File server

During the provision, enable the file server:
![image](https://github.com/NethServer/ns8-docs/assets/804596/2ab65d8b-2517-4b76-a12b-042813131e9e)

Go to the user domain page, click on `File server`:

![image](https://github.com/NethServer/ns8-docs/assets/804596/24357089-496a-4dde-9ae4-f058cc2a9e32)

Access the `Share folders` page and click on `Create shared folder`. Configuration of a folder:
![Screenshot from 2023-11-16 14-00-03](https://github.com/NethServer/ns8-docs/assets/804596/3bef69b5-f8fd-4f47-aa84-1f88203acde4)

You can edit the [ACLs from a Windows client](https://ns8.nethserver.org/en/latest/file_server.html).

:hammer_and_wrench: List the configured folders using `smbclient`
```
runagent -m samba1 /bin/bash
podman exec -ti samba-dc smbclient -L \\localhost
```

## AD replica

You can install another Samba instance on a different node. Samba instances will be configured as [master-master replica](https://ns8.nethserver.org/en/latest/user_domains.html#provider-replicas).

![image](https://github.com/NethServer/ns8-docs/assets/804596/773594a2-4904-4a43-99b8-995ca3ed99ec)


Replicas talk to each other using the WireGuard VPN, with a start topology: beware of this when configuring on worker nodes!

:warning: SysVol is not replicated: no GPO between repliacs nor file server.

# OpenLDAP

[OpenLDAP](https://ns8.nethserver.org/en/latest/user_domains.html#ldap-server-rfc2307) module can be installed **multiple time** per node.

Install it from `Domain and users` page, then provision it:
![image](https://github.com/NethServer/ns8-docs/assets/804596/33e8cf82-9b50-4561-a7f4-bda3f6e1980a)

:hammer_and_wrench: Enable OpenLDAP debug:
```
runagent -m openldap1 /bin/bash
podman exec -i openldap ldapmodify <<EOF
dn: cn=config
changetype: modify
replace: olcLogLevel
olcLogLevel: config stats sync
EOF
SASL/EXTERNAL authentication started
SASL username: gidNumber=101+uidNumber=100,cn=peercred,cn=external,cn=auth
SASL SSF: 0
modifying entry "cn=config"
```

See LDAP content:
```
runagent -m openldap1 /bin/bash
podman exec -i openldap ldapsearch
```


## OpenLDAP replica

All OpenLDAP instance for the same domain are configured as replica in master-master mode.

:tipping_hand_man: Install instances on different nodes to have a real high availability for the user domain provider!

# Password policies

You can change password strength and expiration [policies](https://docs.nethserver.org/projects/ns8/en/latest/user_domains.html#password-policy) from the provider page:
![image](https://github.com/NethServer/ns8-docs/assets/804596/071ab804-e85d-44b7-9acf-5bd1c2626df6)

# User portal

The [user portal](https://docs.nethserver.org/projects/ns8/en/latest/user_domains.html#user-management-portal) can be used by users to change their own password.
It's available at `https://<fqdn>/users-admin/<domain>
Example: `https://dn1.leader.cluster0.gs.nethserver.net/users-admin/ad.leader.cluster0.gs.nethserver.net/#/login`

Access it with the `Administrator` user and try it:
![image](https://github.com/NethServer/ns8-docs/assets/804596/47e233c6-66db-4d06-9652-c2b713555112)

![image](https://github.com/NethServer/ns8-docs/assets/804596/1be6facc-1e39-4ba9-880d-b34fdd490c79)

# External user domains

You can connect also [external LDAP servers](https://ns8.nethserver.org/en/latest/user_domains.html#external-ldap-server):
![image](https://github.com/NethServer/ns8-docs/assets/804596/4da923bf-32dd-4174-9248-55b45a50a58a)


# Quiz

- How many Active Directory instances can ne installed on a cluster? Why?
- How OpenLDAP instances can be be installed on a cluster?
- On which IPs is reachable the Active Directory instance?
- On which IPs is reachable the OpenLDAP instance?

# Q&A

:question: :question: :question: Questions? :question: :question: :question: 