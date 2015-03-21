# Email
No prescribed approach, but suggested:

* Dovecot for remote access to emails
    * IMAPS, POP3S
* Postfix to relay emails
    * relay mails to local directories
    * restrict mail sending to outside to authenticated users (VPN IP range or explicit login)
    * document: set the host as MX for the given domain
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

# Backup
* Backupninja + duplicity + GPG + SFTP
    * data that needs to be fed by user:
        * PGP key
        * a host to backup to, with username and private key to connect
* Backup of any data directories (mysql, mail spools, user accounts, calendar data)
    * daily incremental + weekly full?
* Some docs
    * duplicity [configuration](https://labs.riseup.net/code/projects/backupninja/wiki/Dup) within backupninja
    * RiseUp [overview](https://labs.riseup.net/code/projects/backupninja) of backupninja
    * [explanations and example](http://gosane.fr/?p=603) of using backupninja and duplicity together (French)

# Documentation

See [documentation page](Phase_2_documentation).

# Time estimation

* Backup system: 12 hours
* Dovecot + Postfix: 10 hours
* LDAP: 12 hours
* SPF + DKIM: 10 hours
* SpamAssassin: 6 hours
* Roundcube: 10 hours
* Owncloud: 16 hours
* Documentation: 4 hours

Total : 80 hours - by April 17th