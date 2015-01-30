# Email
No prescribed approach, but suggested:

* Dovecot
* Postfix
* Possibly web interface akin to roundcube? Depends on user's needs. Is Mailpile ready for production? 

  If using Roundcube: Roundcube 2fa

* Some interface for user admin - iRedMail? Something better preferably
* dspam
* opendkim (with documentation about DNS requirements)

# File storage
No prescribed approach - could be:
* Owncloud
* Samba over VPN

# Backup
* Backupninja + duplicity + GPG + SFTP
* Backup of any data directories (mysql, mail spools, user accounts, calendar data) 