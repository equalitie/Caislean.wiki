# General system security
* Lockdown of various insecure components
* Disk encryption

   LUKS encrypted root if feasible - automation should be best-effort, not complete for this aspect. 
* Firewall/ACLs
    * use ``ufw`` or simply push iptables rules through Ansible recipes?
    * do we prefer whitelist or blacklist approach?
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
