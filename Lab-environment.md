## SSH key pair :key: 

Generate a new SSH key `labkey` (and `labkey.pub`)

    ssh-keygen -t ecdsa -f labkey -N ''

Install the key with (replace hostname)

    ssh-copy-id -i labkey.pub root@rl1.dp.nethserver.net

## Access the lab VPS

Login

    ssh -i labkey root@rl1.dp.nethserver.net