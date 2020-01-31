Create backup.sh and save it to the webroot of the project.

    #!/bin/sh
    
    /home/USER/bin/wp db export --path=/home/USER/public_html/DOMAIN/ - | gzip > /home/USER/public_html/DOMAIN/wp-content/backups/backup-DOMAIN-$(date +"%Y-%m-%d").sql.gz && rsync -avz -e "ssh -i /home/USER/.ssh/id_rsa" /home/USER/public_html/DOMAIN/wp-content/backups/ REMOTEUSER@REMOTEHOST:/FOLDER/ && rm /home/USER/public_html/DOMAIN/wp-content/backups/*

Add a call to this file as the crontab. This example runs every day at 2 a.m.

    * 2 * * * sh /home/USER/public_html/DOMAIN/backup.sh