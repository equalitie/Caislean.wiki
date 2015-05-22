# XMPP

Wikipedia has a great [comparative list](https://en.wikipedia.org/wiki/Comparison_of_XMPP_server_software). Security of setup can be estimated with [xmpp.net](https://xmpp.net/). Associated DNS configuration is documented [here](https://prosody.im/doc/dns).

* Prosody
    * exists as a Debian package
    * can [authenticate](https://prosody.im/doc/authentication) against LDAP (several possibilities: [integrated Cyrus SASL](http://blogs.mafia-server.net/nur-bahnhof/2013/12/prosody-authentification-ldapactivedirectory/) support, add-on modules for dovecot or direct LDAP auth, ...) ; even though it creates a redundancy with the possibility to authenticate against LDAP through Dovecot, we will authenticate against LDAP through Cyrus SASL for the following reasons:
        * dovecot authentication requires a Prosody modules not packaged in Debian, while cyrus auth doesn't
        * if in the future we want systems with separated components, having to install Dovecot just to provide authentication to Prosody may be a bit overkill
    * written in Lua
    * must use system's TLS certs for c2s and s2s connections, see [documentation](https://prosody.im/doc/configure)
* Openfire (easy configuration/admin)
    * does not exist as a Debian package
    * requires Java
* Conferencing software like Jitmeet if feasible 

# Documentation

See [dedicated page](Phase_4_documentation).