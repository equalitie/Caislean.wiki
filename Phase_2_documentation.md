Setting up email service, file storage and sharing, and backup.

# Information and data to gather

Make sure you have the following:

- the IP address and full hostname of your server;
- a secure host accessible with SSH and a particular login, where the backup of the main system will be used (example user login for this documentation will be `backup-user`);
- a SSH keypair to access that host with the given login;
- a PGP key, used to encrypt the backups;
- the domain name for which your host will be managing emails (for instance,`example.org`);
- full access to DNS management for this domain

# Setting up the e-mail service

## Register the server as mail exchanger in DNS entries

Add the following DNS entries to your zone:

    mail   IN    A      <server-public-ip>
    @      IN    MX     10 mail

If, in addition, if your server has a public IPv6 address, add this entry:

    mail   IN    AAAA  <server-public-ipv6>

## Anti-spam DNS entries

### SPF DNS entry

Add the following entries to your DNS zone:

    @      IN    TXT   "v=spf1 mx ip4:<server-public-ip> ip6:<server-public-ipv6> -all"
    @      IN    SPF   "v=spf1 mx ip4:<server-public-ip> ip6:<server-public-ipv6> -all"

### DKIM DNS entry

# Setting up backup

You need another server (named `backup-server` for the example) where the server can send its backups periodically.

Create an SSH keypair for user `backup-user` on `backup-server`:

    ssh-keygen -t rsa -b 4096 -N "" -f backup.key

SFTP-only with chroot [howto](http://passingcuriosity.com/2014/openssh-restrict-to-sftp-chroot/).

The SSH public key fingerprints of the backup server should also be known by the main server.

# Managing users

How to grant and revoke access to owncloud and email service by interacting with the LDAP database...

## Adding a user

## Revoking access