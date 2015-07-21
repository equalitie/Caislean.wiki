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
    - [hack for OVH](http://markus.heberling.net/2014/09/10/install-custom-operating-systems-on-soyoustart-com/) without a KVM/IP

# Initial Debian setup

Access the remote console to take control of the installation process, as specified by the hosting provider.

## Debian Installation process

During installation, make sure you choose secure passwords for user ``root`` as well as the user account.

For disk partitioning, select "_Use entire disk and set up encrypted LVM_". Make sure you use a secure passphrase.

After partitioning the disk and installing basic packages, the "Software Selection" dialog will open. Only check _SSH server_ and _Standard system utilities_, leave the rest unchecked.

At the end of the installation process, when it asks for reboot, choose "Go back" and select "Execute a shell". Then, run these commands to obtain root access to the system being installed:

    chroot /target/
    mount /proc
    mount /sys
    bash

Install the ``dropbear`` package:

    aptitude install dropbear

Copy your SSH public key to the non-root user's authorized keys file, in ``/home/user/.ssh/authorized_keys``. Make sure this file belongs to the user, not root, with the right permissions.

Copy your SSH public key a second time, to the file ``/etc/initramfs-tools/root/.ssh/authorized_keys``. Edit that file and prepend the following string at the very beginning of the file, before ``ssh-rsa``:

    command="cat - >/lib/cryptsetup/passfifo" 

Unless your hoster provides DHCP, setup a static IP configuration in ``/etc/initramfs-tools/initramfs.conf``, by adding a line that follows this syntax:

    IP=<local_IP>::<gw_IP>:<netmask>:<hostname>:<network_interface>:off

where (you can find examples [here](https://projectgus.com/2013/05/encrypted-rootfs-over-ssh-with-debian-wheezy/)):

- ``<local_IP>`` is the public IP address assigned to your server
- ``<gw_IP>`` is your hoster's Internet gateway IP address
- ``<netmask>`` is your host's network mask using an IP format (your public IP and the gateway IP must be in the same subnet)
- ``<hostname>`` is your server's hostname, as you configured during the installation process
- ``<network_interface>`` is the network interface name connected to the Internet, typically ``eth0`` (check this using ``ip address show up``)

Run this command to ensure the network is enabled within the initramfs (change ``eth0`` to your actual network interface name if necessary):

    grep DRIVER= /sys/class/net/eth0/device/uevent | cut -d= -f2 >>/etc/initramfs-tools/modules

Rebuild the initramfs:

    update-initramfs -u

The file ``/etc/network/interfaces`` needs a little tweeking to ensure the network is setup properly: add this line to the configuration of your Internet network interface (again, probably ``eth0``)

        pre-up ifdown eth0

Exit the shell, you will have to type ``exit`` three times.

Select "Finish the installation".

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

### Configure local parameters

Copy the file ``ansible_hosts.example`` to ``ansible_hosts`` and edit it by specifiying the hostname or IP address of your server as well as the username you set during the installation.

Copy ``site.yml.example`` to ``site.yml`` and edit it to specify necessary parameters:

- `admin_email`: your email address, where security notifications and alerts will be sent by the server;
- `tls_directory`:  a local (on the machine where you install Ansible, not on the server) directory you will use to manage your TLS certification authority for access management of your VPN server (in this documentation we will use ``/home/user/sec_comms_admin/tls`` as an example);
- `fqdn`: the full hostname of your server;
- `monitored_interface`: the list of network interfaces of your server that are connected to the internet and that will be monitored by the Intrusion Detection System (IDS) software Suricata (in the examples above, we used `eth0`);
- `server_addresses`: the list of IP addresses and/or blocs assigned to your server, which will notably be used to properly configure Suricata.

### TLS certificates creation

Copy the empty TLS certicate management directory provided with the repository into a local directory of your choice, for instance `/home/user/sec_comms_admin/` and move to that directory:

    cp -Rn tls /home/user/sec_comms_admin
    cd /home/user/sec_comms_admin/tls/

Create the root CA certificate. It will be used both by the VPN server to authenticate the connecting clients, as well as by the clients to authenticate the server.

    umask 0077
    export NSCERTTYPE="" EKU=""
    openssl req -config openssl.cnf -new -x509 -out ca.crt.pem -keyout ca.key.pem

Create an empty Certificate Revocation List:

    openssl ca -config openssl.cnf -out crl.pem -gencrl

Now create a certification request for your VPN server and certify it with your new CA:

    export NSCERTTYPE="server" EKU="serverAuth"
    openssl req -config openssl.cnf -new -nodes -out server.csr.pem -keyout server.key.pem
    openssl ca -config openssl.cnf -in server.csr.pem -out server.crt.pem
    rm -f server.csr.pem

Finally, create Diffie-Hellmann parameters file:

    openssl dhparam -out dhparam.pem 2048

Note that the files `ca.crt.pem`, `ca.key.pem`, `server.crt.pem`, `server.key.pem` and `dhparam.pem` must exactly have these respective names as both the Ansible recipies and `openssl.cnf` use them.

# Finish setup

Ensure Python is installed on the remote server: 

    ssh root@server "apt-get install -y python python-apt"

Push Ansible recipes to the server:

    ansible-playbook -i ansible_hosts site.yml

# Managing VPN clients

## Authorizing a new client

### Step 1 (client machine): key and certificate signing request creation

The client that wishes to access the VPN must first generate a certificate signing request (CSR), to be handed over to the VPN administrator.

#### Windows clients

[Install](https://openvpn.net/index.php/open-source/downloads.html) OpenVPN, make sure all components are enabled at install-time. After installation, the system may neet to be rebooted. In addition, the executable ``C:\Program Files\OpenVPN\bin\openvpn-gui.exe`` may need to have explicit full administrator privileges to run properly.

Run a command prompt with administrator privileges by typing `cmd` in the Start menu search field and hitting ``CTRL`` + ``SHIFT`` + ``ENTER``.

Move to the OpenVPN TLS directory and create a key and CSR:

    cd "C:\Program Files\OpenVPN\easy-rsa"
    openssl req -nodes -newkey rsa:4096 -keyout client.key.pem -out client.csr.pem

Hand over the file `C:\Program Files\OpenVPN\easy-rsa\client.csr.pem` to the VPN administrator.

#### GNU/Linux clients

The CSR can be created this way:

    openssl req -nodes -newkey rsa:4096 -keyout client.key.pem -out client.csr.pem

The CSR is then in `client.csr.pem`.

### Step 2 (VPN administrator): certification of the new client with the CA certificate

From your local TLS tree (such as `/home/user/sec_comms_admin/tls`), issue the following commands, where `request.csr.pem` is a certification request issued by a client:

    export NSCERTTYPE="client" EKU="clientAuth"
    openssl ca -config openssl.cnf -in request.csr.pem -out certified.crt.pem

Make sure you keep a copy of the certificate produced, as it will be necessary if revoking the access is needed. By default, a copy of each signed certificated is written by `openssl` in the `certificates` subdirectory.

Hand over the newly signed certificate to the client (file `certified.crt.pem`), as well as the root CA certificate (`ca.crt.pem`).

### Step 3 (client machine): Finalize OpenVPN configuration

Use the file `vpn-client/openvpn.conf.example.win32` (from this repository) as a configuration template. Open the file in a text editor. If you run GNU/Linux, rather use the `vpn-client/openvpn.conf.example.unix` sample file.

Put the content of `ca.crt.pem` between the `<ca>` and `</ca>` tags. Repeat the operation for `certified.crt.pem` (both were provided by the VPN administrator), between the `<cert>` and `</cert>` tags.

Repeat the operation with the file `client.key.pem` generated at step 1 and located in `C:\Program Files\OpenVPN\easy-rsa`, this time between the tags `<key>` and `</key>`.

Be careful not to add or remove any new-line character during the copy-paste operations, or OpenVPN may fail in reading the certificates and key.

Change the value of the `remote` parameter to the address of the VPN server.

Save the file to `C:\Program Files\OpenVPN\config\sec_comms.ovpn`.

Start OpenVPN:

    Start Menu -> All Programs -> OpenVPN -> OpenVPN GUI

Right-click on the system tray icon that appeared and choose "Connect".

## Revoking access from a client

Move to your TLS management directory, such as  `/home/user/sec_comms_admin/tls/`, and identify the client certificate that you want to revoke (you must have the `crt` file), for example `client.crt.pem`.

Revoke the certificate:

    export NSCERTTYPE="" EKU=""
    openssl ca -config openssl.cnf -revoke client.crt.pem

Generate a new CRL:

    openssl ca -config openssl.cnf -out crl.pem -gencrl

Move back to the `sec_comms` repository tree and use Ansible to update the CRL:

    ansible-playbook --ask-become-pass -i ansible_hosts site.yml