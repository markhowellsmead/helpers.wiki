This information is for OSX.

## Install OSX Fuse

https://osxfuse.github.io/ - use v2.5.0 as v3.8.2 has dependencies which aren't available yet.

## Bash shortcuts
Add the shortcut to your _~/.bash_profile_ file. Then run `source ~/.bash_profile` to update it. Then execute `dev` on the command line to mount your server as a drive.

## Example shortcuts

### Basic version
```bash
alias dev='sudo sshfs -o defer_permissions,noappledouble,IdentityFile=~/.ssh/id_rsa user@dev-server:/ /Volumes/web/mnt/dev'
```

### Version with port
```bash
alias dev='sudo sshfs -o defer_permissions,noappledouble,IdentityFile=~/.ssh/id_rsa user@dev-server:/ /Volumes/web/mnt/dev -p2121'
```