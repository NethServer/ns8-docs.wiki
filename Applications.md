:warning: ensure `Testing` repo is disabled

## Nextcloud

- Create a user, `first.user` in LDAP
- Install, configure with LE certificate and bind to a user domain
- Access Nextcloud as `first.user`

Check the application status page, see the app services

![image](https://github.com/NethServer/ns8-docs/assets/2920838/de43ba4a-5927-4b9f-bb79-3a68e063c438)

Run the Nextcloud CLI tool

    runagent -m nextcloud2 occ status

## NS8 node insight

Ref https://nethserver.github.io/ns8-core/modules/rootless_rootfull/#rootless-vs-rootfull

![image](https://github.com/NethServer/ns8-docs/assets/2920838/9065ea1b-b535-4f19-971a-5de437f61fd1)

List module instances in local node :cowboy_hat_face:

    ls /home

List running modules

    loginctl list-users

Module status

    loginctl user-status nextcloud2

Emergency stop

    loginctl terminate-user nextcloud2

Start module again

    loginctl enable-linger nextcloud2

List of modules started at boot by Systemd (internals)

    ls -1 /var/lib/systemd/linger

## NS8 module insight

Enter the module environment

    runagent -m nextcloud1 bash -l

Pre-RC way :older_adult:

    ssh nextcloud1@localhost 
    runagent bash -l

Module components, list Systemd service units

    systemctl --user --type=service -q

List Podman images

    podman images

List running Podman containers

    podman ps

List Podman volumes

    podman volume ls

List Podman pods

    podman pod ls

System information, by Podman

    podman system info

Execute a command in a running container

    podman exec nextcloud-app cat /etc/os-release

Get an **interactive** shell (which one?)

    podman exec -ti nextcloud-app sh -l

## Logs

- Cluster, Node, App filters
- Substring search
- Time range, lines limit
- Follow

Command line interface

    api-server-logs logs --help

For example

    api-server-logs logs -e module -m tail -n nextcloud2

## Mail

- Rspamd UI
- Customization https://github.com/NethServer/ns8-mail/blob/main/README.md#custom-configuration

## Webtop

- Install and configure

## Quiz

- Why shall we use `loginctl terminate-user` and not `loginctl disable-linger`?
- What are the steps required to run `doveadm` in Mail?

## Q&A

:raised_hand_with_fingers_splayed: :raised_hand_with_fingers_splayed: :raised_hand_with_fingers_splayed:
