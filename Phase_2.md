# Email
No prescribed approach, but suggested:

* Dovecot for remote access to emails
* Postfix to send emails
* User database and authentifcation using LDAP
* Possibly web interface akin to roundcube? Depends on user's needs. If using Roundcube: Roundcube 2fa

* Some interface for user admin - iRedMail? Something better preferably
* spamassassin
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