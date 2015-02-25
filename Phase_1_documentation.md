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

## Debian Installation process

Note: steps tested with Debian net-install CD image.

- enter root password and setup user account
- partitioning: select "use entire disk and set up encrypted LVM"
- enter the disk encryption key: make sure you choose a secure passphrase
- in the "Software Selection" dialog, only check "SSH server" and "Standard system utilities"
- when the installation processes asks for reboot, select "Go back"
- select "execute a shell"
- run this sequence of commands to obtain root access to the system you are installing:
    - ``chroot /target/``
    - ``mount /proc``
    - ``mout /sys``
    - ``bash``
- install dropbear: ``aptitude install dropbear``
- copy your SSH public key to ``/etc/initramfs-tools/root/.ssh/authorized_keys`` using the following syntax: ``command="cat - >/lib/cryptsetup/passfifo" ssh-rsa ...``
- copy it a second time to your user's home directory: ``/home/<user>/.ssh/authorized_keys`` but this time without the ``command="cat - >/lib/cryptsetup/passfifo"`` part
- unless your hoster provides DHCP, setup a static IP configuration in ``/etc/initramfs-tools/initramfs.conf``, by adding a line that follows this syntax: ``IP=<public_IP>::<gateway_IP>:<netmask>:<server_hostname>:<network_interface>:off``, where (you can find examples [here](https://projectgus.com/2013/05/encrypted-rootfs-over-ssh-with-debian-wheezy/)):
    - ``<public_IP>`` is the public IP address assigned to your server
    - ``<gateway_IP>`` is your hoster's Internet gateway IP address
    - ``<netmask>`` is your host's network mask using an IP format (your public IP and the gateway IP must be in the same subnet)
    - ``<server_hostname>`` is your server's hostname, as you configured during the installation process
    - ``<network_interface>`` is the network interface name connected to the Internet, typically ``eth0`` (check this using ``ip address show up``)
- run ``grep DRIVER= /sys/class/net/eth0/device/uevent | cut -d= -f2 >>/etc/initramfs-tools/modules`` (change ``eth0`` to your network interface name if necessary)
- update the initramfs: ``update-initramfs -u``
- edit ``/etc/network/interfaces`` and add this line to the configuration of your Internet network interface (again, probably ``eth0``): ``pre-up ifdown eth0``
- exit the shell (you will have to type ``exit`` three times)
- select "Finish the installation"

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

Copy ``site.yml.example`` to ``site.yml`` and edit it to specify necessary parameters: your email address in the variable ``admin_email`` and a local directory you will use to manage your TLS certification authority for access management of your VPN server, in the variable ``tls_directory``. In this documentation we will use ``/home/user/sec_comms_admin/tls`` as an example for this directory.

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

Go back to the `sec_comms` local repository. Edit `site.yml` and set the `tls_directory` variable to`/home/user/sec_comms_admin/tls` (or whatever you chose for your local TLS management directory).

# Finish setup

Push Ansible recipes to the server:

    ansible-playbook -i ansible_hosts site.yml

# Managing VPN clients

## Authorizing a new client

### Step 1: key and certificate signing request creation on the client

The client that wishes to access the VPN must first generate a certificate signing request (CSR), to be handed over to the VPN administrator.

#### Windows clients

- make sure OpenVPN is installed
- edit the file `C:\Program Files\OpenVPN\easy-rsa\vars` and make the following changes:
    - set `KEY_SIZE` to 4096
- open a command line prompt
- run `cd "C:\Program Files\OpenVPN\easy-rsa"`
- run `vars` followed by `clean-all`
- run `pkitool --interact --csr yourname`

Hand over the file `C:\Program Files\OpenVPN\easy-rsa\keys\yourname.csr` to the VPN administrator.

More explanations on managing keys and certificates with OpenVPN on Windows are [here](https://community.openvpn.net/openvpn/wiki/Easy_Windows_Guide#BuildingCertificatesandKeys).

#### GNU/Linux clients

The CSR can be created this way:

    openssl req -nodes -newkey rsa:4096 -keyout client.key.pem -out client.csr.pem

The CSR is then in `client.csr.pem`.

### Step 2: certification of the new client with the CA certificate by the VPN administrator

From your local TLS tree (such as `/home/user/sec_comms_admin/tls`), issue the following commands, where `request.csr.pem` is a certification request issued by a client:

    export NSCERTTYPE="client" EKU="clientAuth"
    openssl ca -config openssl.cnf -in request.csr.pem -out certified.crt.pem

Make sure you keep a copy of the certificate produced.

Hand over the newly signed certificate to the client (file `certified.crt.pem`), as well as the root CA certificate (`ca.crt.pem`).

### Step 3: Finalize OpenVPN configuration on the client machine

Use the file `vpn-client/openvpn.conf.example` (from this repository) as a configuration template. Open the file in a text editor.

Put the content of `ca.crt.pem` between the `<ca>` and `</ca>` tags. Repeat the operation for `certified.crt.pem` (both were provided by the VPN administrator), between the `<cert>` and `</cert>` tags.

Repeat the operation with the file `yourname.key` generated at step 1 and located in `C:\Program Files\OpenVPN\easy-rsa\keys`, this time between the tags `<key>` and `</key>`.

Change the value of the `remote` parameter to the address of the VPN server.

Save the file to `C:\Program Files\OpenVPN\config\sec_comms.ovpn`.

Finally, start OpenVPN:

    Start Menu -> All Programs -> OpenVPN -> OpenVPN GUI

## Revoking access from a client

Move to your TLS management directory, such as  `/home/user/sec_comms_admin/tls/`, and identify the client certificate that you want to revoke (you must have the `crt` file), for example `client.crt.pem`.

Revoke the certificate:

    openssl ca -config openssl.cnf -revoke client.crt.pem

Generate a new CRL:

    openssl ca -config openssl.cnf -out crl.pem -gencrl

Move back to the `sec_comms` repository tree and use Ansible to update the CRL:

    ansible-playbook -i ansible_hosts site.yml