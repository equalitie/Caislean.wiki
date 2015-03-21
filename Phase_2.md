# Email
No prescribed approach, but suggested:

* Dovecot for remote access to emails
    * IMAPS, POP3S
* Postfix to send emails
    * relay mails to local directories
    * restrict mail sending to outside to authenticated users (VPN IP range or explicit login)
* User database and authentifcation using LDAP
* Possibly web interface akin to roundcube? Depends on user's needs. If using Roundcube: Roundcube 2fa

* Some interface for user admin - iRedMail? Something better preferably
* spamassassin
* SPF
    * document required DNS SPF fields
    * setup SPF verification
* opendkim (with documentation about DNS requirements)

# File storage
No prescribed approach - could be:
* Owncloud
* Samba over VPN

# Backup
* Backupninja + duplicity + GPG + SFTP
    * data that needs to be fed by user:
        * PGP key
        * a host to backup to, with username and private key to connect
* Backup of any data directories (mysql, mail spools, user accounts, calendar data) 