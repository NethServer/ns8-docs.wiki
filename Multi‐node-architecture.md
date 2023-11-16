## Installation

Admin's manual:
- prerequisites -- https://ns8.nethserver.org/en/main/system_requirements.html
- install procedure -- https://ns8.nethserver.org/en/main/install.html

Point your Browser to

    https://<server_ip_or_fqdn>/cluster-admin/

## Cluster administration

Reference https://ns8.nethserver.org/en/main/cluster.html

By pairs, :two_men_holding_hands:/:two_men_holding_hands: leader/worker

UI steps
- Set cluster-admin password
- FQDN validation
- New cluster / New node
- Cluster network
- Add node to cluster

Cluster VPN

    systemctl status wg-quick@wg0
    wg # show
    wg showconf wg0
    cat /etc/wireguard/wg0.conf

Redis

    redis-cli role
    redis-cli monitor
    redis-cli client list type replica

Core updates
- enable `Testing` repo
- Upgrade B2 to RC1

Change the leader node
- reachable leader (Nodes page)
- unreachable leader https://ns8.nethserver.org/en/main/cluster.html#unreachable-leader-node
    
## Audit trail page

Select action `create-task` :information_source: 

## Quiz

- How can I add more WireGuard clients to the cluster VPN?

## Q&A

:raised_hand_with_fingers_splayed: :raised_hand_with_fingers_splayed: :raised_hand_with_fingers_splayed: 