## Generate an EdDSA SSH Key

    ssh-keygen -t ed25519 -C "mark@sayhello.ch"

## Install a Public Key on a remote server

    ssh-copy-id -i ~/.ssh/id_rsa.pub user@123.45.56.78

