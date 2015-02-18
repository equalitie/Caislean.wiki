Steps for setting up the infrastructure.

# Information to provide

Some data cannot be determined by the automatic installation system and consequently have to be provided during installation:

- administration (root) password
- an SSH public key
- domain name
- email address

# Order a dedicated server

Requirements:

- the operating system must be the latest Debian stable
- the server must have at least 2GB RAM, 500GB hard disk, 100Mbit/s bandwidth
- remote access to the screen and keyboard with KVM/IP is necessary to setup full-disk encryption at install time

# Initial Debian setup

Access the remote console to take control of the installation process, as specified by the hosting provider.

## Required packages

Make sure the following packages are installed:

- ``openssh-server``
- ``python`` version 2.4 or later

## Configuration

Note: steps tested with Debian net-install CD image.

- enter root password and setup user account
- partitioning: select "use entire disk and set up encrypted LVM"
- when the installation processes asks for reboot, select "Go back"
- select "execute a shell"
- run ``chroot /target/``, ``mount /proc`` and ``bash``: this provides root access to the system currently being installed
- install dropbear: ``aptitude install dropbear``
- copy your your SSH public key to ``/etc/initramfs-tools/root/.ssh/authorized_keys`` using the following syntax: ``command="cat - >/lib/cryptsetup/passfifo" ssh-rsa ...``
- copy it a second time to your user's home directory: ``/home/<user>/.ssh/authorized_keys``
- unless your hoster provides DHCP, setup a static IP configuration in ``/etc/initramfs-tools/initramfs.conf``, as explained [here](http://www.eugenemdavis.com/set-static-ip-initramfs)
- update the initramfs: ``update-initramfs -u``
- exit the shell

## Finish installation

Reboot the server when the installation is complete. When the initramfs starts, it should setup its network configuration and start the dropbear SSH server.

Unlock the root disk from your machine using this command:

    echo -n yourpassphrase|ssh -o UserKnownHostsFile=~/.ssh/known_hosts.initramfs root@yourserver

The system will startup as soon as the root disk has been successfully unlocked. Once it has finished booting, it is possible to login using:

    ssh username@yourserver

# Setup local machine

## Install Ansible

Probably available in your distro's repository. Make sure `openssl` is installed.

## Clone the sec_comms repository

    git clone https://github.com/equalitie/sec_comms/

Move into the local copy of the repository:

    cd sec_comms/

## Configure local Ansible installation

### Server specification

Copy the file ``ansible_hosts.example`` to ``ansible_hosts`` and edit it by specifiying the hostname or IP address of your server as well as the username you set during the installation.

Specifiy your email address in ``site.yml`` (variable ``admin_email``). It will be used to send security notifications, packages upgrades, etc.

### TLS certificates creation

Copy the empty TLS certicate management directory provided with the repository into a local directory of your choice, for instance `/home/user/sec_comms/` and move to that directory:

    cp -R tls /home/user/sec_comms
    cd /home/user/sec_comms/tls/

Create the root CA certificate. It will be used both by the VPN server to authenticate the connecting clients, as well as by the clients to authenticate the server.

    umask 0077
    export NSCERTTYPE="" EKU=""
    openssl req -config openssl.cnf -new -x509 -out ca.crt.pem -keyout ca.key.pem
    touch crl.pem

Now create a certification request for your VPN server and certify it with your new CA:

    export NSCERTTYPE="server" EKU="serverAuth"
    openssl req -config openssl.cnf -new -nodes -out server.csr.pem -keyout server.key.pem
    openssl ca -config openssl.cnf -in server.csr.pem -out server.crt.pem
    rm -f server.csr.pem

Go back to the `sec_comms` local repository. Edit `site.yml` and set the `tls_directory` variable to`/home/user/sec_comms/tls` (or whatever you chose for your local TLS management directory).

# Finish setup

Push Ansible recipes to the server:

    ansible-playbook -i ansible_hosts site.yml

# Managing VPN clients

## Authorizing a new client

From your local TLS tree (such as `/home/user/sec_comms/tls`), issue the following commands, where `request.csr.pem` is a certification request issues by a client:

    export NSCERTTYPE="client" EKU="clientAuth"
    openssl ca -config openssl.cnf -in request.csr.pem -out certified.crt.pem

Make sure you keep a copy of the certificate produced.

## Revoking access to a client

- append the client's certificate to `/home/user/sec_comms/tls/crl.pem`;
- push the ansible recipes to the server to update the CRL on the server.