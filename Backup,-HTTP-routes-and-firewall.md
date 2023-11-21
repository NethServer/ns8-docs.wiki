# Backup

## Cluster backup

First things first: setup a passphrase to encrypt the [cluster backup](https://docs.nethserver.org/projects/ns8/en/latest/backup.html).
![image](https://github.com/NethServer/ns8-docs/assets/804596/9922e4b9-808d-43c3-9683-5e5479ff9ef0)

The cluster configuration backup is used to restore the system in case of a disaster.
It contains also the configuration of data backup repositories.

:warning: If you loose the passphrase of the cluster backup, you will not be able also to recover the data backup!

## Data backup

Data backup are executed with `restic`: a new restic encryption key is randomly generated when a backup repositories is created.
Create a new backup repository for local storage:
![image](https://github.com/NethServer/ns8-docs/assets/804596/0533cd23-1201-4ff9-b273-02797a68d1fd)

You can [attach the local storage to a custom disk](https://docs.nethserver.org/projects/ns8/en/latest/backup.html#local-storage).

:hammer_and_wrench: Prepare a fake disk to be attached to local backup repository:
```
dd if=/dev/zero of=/fakedisk bs=1M count=4096
mkfs.ext4  /fakedisk
podman volume create --label org.nethserver.role=backup --opt=device=/fakedisk --opt=o=noatime backup00
echo BACKUP_VOLUME=backup00 > /var/lib/nethserver/node/state/rclone-webdav.env
systemctl restart rclone-webdav.service
podman volume rm rclone-webdav
```

:tipping_hand_man: You can configure a custom restic encryption key during backup repository creation.
![image](https://github.com/NethServer/ns8-docs/assets/804596/2b1e0cb3-8395-4719-9056-98d65b4af9ad)


Now schedule a backup:

1. What

![image](https://github.com/NethServer/ns8-docs/assets/804596/ac8b29e9-03e4-473a-8626-6d38fe3e64b8)

2. Where

![image](https://github.com/NethServer/ns8-docs/assets/804596/a1db74ba-2126-4791-b42a-98fca352c10c)

3. When and how long

![image](https://github.com/NethServer/ns8-docs/assets/804596/ae21cb14-8814-4f7f-9da2-2aea341ea4ee)


:tipping_hand_man:  You can schedule multiple backup for one or more modules.
Example: if Nextcloud data are very important to you, you can schedule a daily backup to a remote cloud provider and schedule an hourly backup to local storage.

Backup status and disk occupation are available from `Backup` page under `Schedule` section, example:
![image](https://github.com/NethServer/ns8-docs/assets/804596/9488da99-e0dc-4986-bd9e-ee50d872f610)

:tipping_hand_man: You can search for backup logs directly from the `System logs` page:
![image](https://github.com/NethServer/ns8-docs/assets/804596/bf253730-8b1f-461a-bef5-b3c1f9baa098)

Backup a new module:
- Access the `Software Center` page and install `Dokuwiki`, then configure the `Dokuwiki` instance
  If you want, just access the application and write something to the wiki
- Configure a backup for Dokuwiki and execute it

:hammer_and_wrench: Verify the backup status from command line:
```
runagent -m dokuwiki1 /bin/bash
systemctl --user list-timers
systemctl --user status backup1.timer
```

# Module restore

Access again the wiki and delete the page. 

It's now time to [restore](https://docs.nethserver.org/projects/ns8/en/latest/backup.html#application-restore) the lost page from backup!
Access the `Backup` page, on the bottom click on `Restore an app`:
![image](https://github.com/NethServer/ns8-docs/assets/804596/cd7867a8-f49d-4c06-b2a0-95ef951b305a)

Select the app instance to restore and tick the `Replace existing <xxx> instance`:
![image](https://github.com/NethServer/ns8-docs/assets/804596/83bb09cb-ffe2-4806-905d-9edcd0c952a9)

Select the destination and run restore.
At the end, the `dokuwiki1` instance should be replaced with the restored one.

:warning: if you are still logged into the system as `dokuwiki1`, the restore will fail with the following error:
```
userdel: user dokuwiki1 is currently used by process 19853
```

# HTTP routes

All web applications can be access from the [Traefik HTTP proxy](https://docs.nethserver.org/projects/ns8/en/latest/proxy.html).
Traefik is the TLS terminator for all web applications, it can request Let's Encrypt [TLS certificates](https://docs.nethserver.org/projects/ns8/en/latest/certificates.html) usable also inside other applications like the mail server.

There is a one HTTP proxy per node.
You can see current configuration by accessing the `Settings` page and clicking the `HTTP routes` card.
![image](https://github.com/NethServer/ns8-docs/assets/804596/bebbf744-a05c-429f-8e9e-4d357790bdb4)

Rules created by modules can't be modified, but it's possible to create custom rules. 

Create a custom rule for the the user portal:

1. Access the "Domains and Users" section.
2. Click on the label "N provider" for the domain you are interested in.
3. Remember the name of the provider under the `Providers` section.
4. Go to `Settings` -> `Routes`.
5. Select the route with the provider's name you identified earlier, suffixed with `-amld`.
6. Click on it and copy the URL field that appears in the modal.
7. Use this URL to create the custom route.

:warning: When configuring an application with Let's Encrypt certificate, such certificate can't be removed!

# Firewall

NS8 comes with a [built-in firewall](https://docs.nethserver.org/projects/ns8/en/latest/firewall.html) to protect local running applications.

You can see the firewall rules from the nodes page:
![image](https://github.com/NethServer/ns8-docs/assets/804596/d572ae92-20af-463c-be22-b912079d2d3c)

List of open ports:
![image](https://github.com/NethServer/ns8-docs/assets/804596/fbee8f08-c58d-444c-a9cb-0cb779788af0)


:hammer_and_wrench: You can list currently open port also from command line. Type as root:
```
firewall-cmd --list-all
```

Or:
```
nft list table inet firewalld
```

## Change SSH port

```
# Make sshd listen on :22 and :2222
printf "Port 22\nPort 2222\n" > /etc/ssh/sshd_config.d/10-ports.conf
# Authorize sshd to listen port 2222
semanage port -a -t ssh_port_t -p tcp 2222
# Change Firewalld SSH service configuration to use port 2222
firewall-cmd --permanent --service=ssh --add-port=2222/tcp
firewall-cmd --permanent --service=ssh --remove-port=22/tcp
# Restart service and apply new firewall configuration
systemctl restart sshd
firewall-cmd --reload
```

Source: https://community.nethserver.org/t/ns8-change-node-ssh-port-22-permanently/22397/6?u=davidep

# Cockpit

[Can I use Cockpit on NS8?](https://docs.nethserver.org/projects/ns8/en/latest/faq.html#does-nethserver-8-have-cockpit) Maybe.


# Quiz

- Can I execute a backup to a machine in a LAN? What protocols are supported in this scenarios?

# Q&A

:question: :question: :question: Questions? :question: :question: :question: 