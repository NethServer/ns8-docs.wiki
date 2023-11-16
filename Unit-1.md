## Access the lab VPS

Generate a new SSH key `labkey` (and `labkey.pub`)

    ssh-keygen -t ecdsa -f labkey -N ''

Install the key with (replace hostname)

    ssh-copy-id -i labkey.pub root@rl1.dp.nethserver.net

Login

    ssh -i labkey root@rl1.dp.nethserver.net

## Installation

Admin's manual:
- prerequisites -- https://ns8.nethserver.org/en/main/system_requirements.html
- install procedure -- https://ns8.nethserver.org/en/main/install.html

Point your Browser to

    https://<server_ip_or_fqdn>/cluster-admin/

## Multinode training

By pairs :two_men_holding_hands: :two_men_holding_hands: 

UI steps
- Set cluster-admin password
- FQDN validation
- New cluster / New node
- Cluster network




