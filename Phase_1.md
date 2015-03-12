# General system security
* Lockdown of various insecure components
    * packages installed by default that should be deleted?
       * ``exim4``?
       * NFS utilities
    * services/daemons to be stopped or reconfigured?
       * disable remote SSH root login (use ``su`` or ``sudo``)
    * file permissions that should be fixed?
* Disk encryption
    * encrypted rootfs: one condition: ability to access Debian installation process to perform a few manual tasks OR some rescue system that allows to mount disk and chroot into the installation: which hosters provide this?
        * [Digicube](https://www.digicube.fr/) provides SSH access to the installation process
    * requires ``dropbear``
    * relevant documentation [here](http://blog.neutrino.es/2011/unlocking-a-luks-encrypted-root-partition-remotely-via-ssh/) and [here](https://projectgus.com/2013/05/encrypted-rootfs-over-ssh-with-debian-wheezy/)

* Checksum of ``/boot`` partition
* Firewall/ACLs
    * use ``ufw`` or simply push iptables rules through Ansible recipes?
    * do we prefer whitelist or blacklist approach?
* IDS with Snort or Suricata, using Emerging threats [rules](http://emergingthreats.net/open-source/etopen-ruleset/)
* automatic updates or apt mail notifications: what about ``apticron``?
* SSHD lockdown - cipher and key exchange list audit
    * it does not seem that changing/restricting SSH cipherlist would lead to any significant improvement of security (see [here](https://security.stackexchange.com/questions/39756/secure-configuration-of-ciphers-macs-kex-available-in-ssh))
* Logging + local mail setup
* chkrootkit/lynis/tiger auditing 
    * using chkrootkit and rkhunter for periodic tests
    * lynis looks better for one-time tests: can be used to assess the global security of this project
    * tiger relies on tripwire, which seems more complex to understand and requires manual key creation a boot time: maybe we can include it later
* Not an exhaustive list, suggestions welcome! 

# VPN access
* IPSec/PPTP if feasible to automate
* OpenVPN at a minimum
* Focus must be on accessibility for non-technical users. 

# Internet access
* Simple iptables masquerade rules for internet access via VPN network
* Local dnsmasq daemon with logging of queries

# Documentation

See [documentation page](Phase_1_documentation) destinated to end-user (the system administrator).

# Timeline

- disk encryption: done
- lockdown of insecure components & automatic apt notifications: done
- firewall: done
- OpenVPN, internet access (masquerade) and dnsmasq: done
- SSHD lockdown & cipherlist, ``/boot`` checksumming: by Feb. 19th
- IDS setup: by Feb. 23rd