Setting up email service, file storage and sharing, and backup.

# Information and data to gather

Make sure you have the following:

- the IP address and full hostname of your server;
- a secure host accessible with SSH and a particular login, where the backup of the main system will be used (example user login for this documentation will be `backup-user`);
- the domain name for which your host will be managing emails (for instance,`example.org`);
- full access to DNS management for this domain

The machine from which you are running Ansible should have the `python-netaddr` package (or equivalent) installed. 

# Setting up the e-mail service

## Register the server as mail exchanger in DNS entries

Add the following DNS entries to your zone:

    mail   IN    A      <server-public-ip>
    @      IN    MX     10 mail

If, in addition, if your server has a public IPv6 address, add this entry:

    mail   IN    AAAA  <server-public-ipv6>

## Anti-spam SPF and DKIM setup

### SPF DNS entry

Add the following entries to your DNS zone:

    @      IN    TXT   "v=spf1 mx ip4:<server-public-ip> ip6:<server-public-ipv6> -all"
    @      IN    SPF   "v=spf1 mx ip4:<server-public-ip> ip6:<server-public-ipv6> -all"

### DKIM setup

Configure `dkim_directory` the setting in `site.yml` with a local path you will use to manage your DKIM keys. For the example we will use `/home/user/sec_comms_admin/dkim`.

Move to that directory and create an RSA keypair (use exactly `dkim.priv` and `dkim.pub` as filenames):

    cd /home/user/sec_comms_admin/dkim
    umask 077
    openssl genrsa -out dkim.priv 4096
    openssl rsa -in dkim.priv -out dkim.pub -pubout

The file `dkim.pub` contains the DKIM RSA public key for your domain. It will appear in a `TXT` DNS record as a one-line string. Obtain this one-line string from `dkim.pub` like this:

    tail -n +2 dkim.pub | head -n -1 | tr -d '\n'

Finally, add the following DNS entry to your domain, replacing `...` by the result of the previous command:

    dkim1._domainkey  IN    TXT  "v=DKIM1; k=rsa; p=..."

# Setting up backups

## Create a PGP key pair for encrypting backups

A dedicated PGP keypair is necessary to secure the backups. Create, on your local machine, a new key pair. For the example, we suppose the long ID (16 last digits of the fingerprint) of this new key is `0x1234567890ABCDEF`.

Move to a directory dedicated to managing files related to the backup management, for instance `/home/user/sec_comms_admin/backup_security/`, and export both the public and private key to the same file `backup.key.pgp`:

    umask 077
    gpg -a --export 0x1234567890ABCDEF >backup.key.pgp
    gpg -a --export-secret-keys 0x1234567890ABCDEF >>backup.key.pgp

## Allow access from main server on the backup server

On your local machine (where Ansible runs), move into your backup management directory and create an SSH keypair with an empty passphrase:

    cd /home/user/sec_comms_admin/backup_security/
    ssh-keygen -t rsa -b 4096 -N "" -f backup.key.ssh

Add the public key (stored locally in `backup.key.ssh.pub`) to the file `/home/backup-user/.ssh/authorized_keys` on the backup server, with the following syntax:

    command="/usr/lib/openssh/sftp-server",no-port-forwarding,no-X11-forwarding,no-agent-forwarding,no-pty ssh-rsa ....

We don't want to allow the user from changing this file or putting custom `.bashrc` or `.profile` files that could execute arbitrary commands. We only want the user to be able to upload and download their files. Hence, we need to restrict the permissions. Issue the following commands as `root`:

    chown -R root:backup-user /home/backup-user
    chmod 0750 /home/backup-user/.ssh /home/backup-user
    chmod 0640 /home/backup-user/.ssh/authorized_keys
    rm -f /home/backup-user/.bash* /home/backup-user/.profile
    
Finally, create a subdirectory where the user has full read and write access to put the files:

    mkdir /home/backup-user/backup
    chown backup-user:backup-user /home/backup-user/backup

`/home/backup-user/backup` is the directory that will be specified in the Ansible configuration (see below).

## Collect the backup server's SSH public keys

On the backup server, display all the actual public keys with:

    cat /etc/ssh/ssh_host_*_key.pub | cut -d" " -f1,2

Each line corresponds to one public key. In the following parapgraph, we see how to configure the Ansible installation with these keys.

## Configure local setting for the backup system

Edit `site.yml` and configure the following settings:

- `backup_security_directory`: the equivalent of `tls_directory` but this time it is a local directory where files related to the backup system will be stored (we use `/home/user/sec_comms_admin/backup_security/` for the example);
- `backup_pgp_key_id`: the long ID (format `0x1234567890ABCDEF`) of the PGP key used to encrypt and sign the backups - make sure you enclose it between quotes;
- `backup_ppg_passphrase`: the PGP key passphrase;
- `backup_remote_ip`: the IP address of the backup server;
- `backup_remote_ssh_port`: the SSH port of the backup server (usually 22);
- `backup_remote_login`: the remote login on the backup server to use when sending the backups (we use `backup-user` here as an example);
- `backup_remote_dir`: where to store the backups on the remote server (it must have read and write access by `backup-user`);
- `backup_remote_ssh_keys`: the list of the backup server's SSH public keys, one per line, using the following syntax:

        backup_remote_ssh_keys:
          - ssh-rsa AAAAB3NzaC1y....
          - ssh-dss AAAAB3NzaC1kc...
          - ecdsa-sha2-nistp256 AAAAE2Vj...

# Managing users

How to grant and revoke access to owncloud and email service by interacting with the LDAP database.

## Administrator account configuration

You need to setup an administrator password for the LDAP management.

In `site.yml`, set `ldap_admin_pass` to the value of this password.

## Adding a user

Here are the attributes to set:

- `cn`: user's common name
- `mail`: the actual email address of the user
- `mailbox`: local user ID to deliver the mail to
- `userPassword`: user's password (use `ldappasswd` to set, see below)

Create a LDIF file on your server, called for instance `newuser.ldif`, with the following content:

    dn: cn=LDAP Test User, ou=mail, dc=example, dc=org
    cn: LDAP Test User
    objectclass: organizationalRole
    objectclass: simpleSecurityObject
    objectclass: mailAccount
    mail: test@example.org
    mailbox: test/
    userPassword: 

Add the user into the database with the following command (you will be prompted for the LDAP admin password):

    ldapadd -W -D cn=admin,dc=example,dc=org -f newuser.ldif

If the user has successfully been added, you can delete the LDIF file:

    rm newuser.ldif

The user's password can be set using the following command:

    ldappasswd -W -S -D cn=admin,dc=example,dc=org "cn=LDAP Test User,ou=mail,dc=example,dc=org"

You will be prompted to enter twice the new user's password and then to enter your administrator password.

The new user's login will be their full email address (`test@example.org`).

## Revoking access

To delete a user's account, simply remove their LDAP coresponding entry:

    ldapdelete -W -D cn=admin,dc=example,dc=org "cn=LDAP Test User,ou=mail,dc=example,dc=org"

# Configuring Owncloud

## MySQL passwords

Owncloud uses MySQL to store its data. MySQL will be initialized by the Ansible recipe, with a root password that you need to specify in `site.yml`, with the parameter `mysql_root_password`.

Additionally, you need to specify a password for the `owncloud` user, using the `owncloud_mysql_password` setting. This is the user that will be used by Owncloud to access its own database.

## Finalizing Owncloud setup

### Administrator account

As soon as Owncloud has been setup by Ansible, use your browser to connect to the following address:

    https://server.example.org/owncloud/

This will display the Owncloud initial configuration page. Configure the required settings as follows:

- specify a new administrator account
- leave the default storage folder to `/var/www/owncloud/data`
- select MySQL as database backend
- use `owncloud` for both database name and username, and fill in the password you already set in `site.yml` (parameter `owncloud_mysql_password`)

### Connection to the LDAP directory

Log into Owncloud using your new administrator account. Use the button in the upper-left corner and select the _Apps_ screen. Go the the _Not enabled_ tab and enable the _LDAP user and group backend_ application with the _Enable_ button.

Click on your login in the upper-right corner and select _Admin_ and scroll down to the LDAP configuration. Configure the application as follows:

- use `localhost` for server and 389 for port;
- leave User DN and password empty;
- set _Base DN_ to `ou=mail, dc=example, dc=org` (replace `dc=example, dc=org` by what corresponds to your actual domain name)
- in the User filter tab, enter `objectClass=mailAccount` as raw filter
- in the Login filter tab, enter `mail=%uid` as raw filter
- in the Group filter tab, enter `objectClass=mailAccount` as raw filter
- select the Advanced tab, scroll down and click on the Save button