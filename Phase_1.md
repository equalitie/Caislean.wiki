# General system security
* Lockdown of various insecure components
    * packages installed by default that should be deleted?
       * ``exim4``?
       * NFS utilities
    * services/daemons to be stopped or reconfigured?
       * disable remote SSH root login (use ``su`` or ``sudo``)
    * file permissions that should be fixed?
* Disk encryption

  LUKS encrypted root if feasible - automation should be best-effort, not complete for this aspect. Feasiblity at install time is possible if the hoster provides relevant features such as KVM/IP remote access to overlook the Debian installation process and enter LUKS password when required.

  Custom InitramFS probably needed, with Dropbear support. [RescueInitramfs](https://wiki.debian.org/RescueInitramfs) seems convenient.

  Encryption of non-root mountpoints is easier.

  Input of LUKS password at boot-time can be done by building an initramfs with built-in SSH server.

  Some [options suggestions](https://wiki.archlinux.org/index.php/Dm-crypt/Device_encryption#Encryption_options_for_LUKS_mode) for LUKS.

* Checksum of ``/boot`` partition
* Firewall/ACLs
    * use ``ufw`` or simply push iptables rules through Ansible recipes?
    * do we prefer whitelist or blacklist approach?
* IDS with Snort or Suricata, using Emerging threats [rules](http://emergingthreats.net/open-source/etopen-ruleset/)
* automatic updates or apt mail notifications: what about ``apticron``?
* SSHD lockdown - cipher and key exchange list audit
* Logging + local mail setup
* chkrootkit/lynis/tiger auditing 
  
  As is seen fit by the implementer - no one route is recommended. 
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