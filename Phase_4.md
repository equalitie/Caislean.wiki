# XMPP

Wikipedia has a great [comparative list](https://en.wikipedia.org/wiki/Comparison_of_XMPP_server_software). Security of setup can be estimated with [xmpp.net](https://xmpp.net/). Associated DNS configuration is documented [here](https://prosody.im/doc/dns).

* Prosody
    * exists as a Debian package
    * can [authenticate](https://prosody.im/doc/authentication) against LDAP (several possibilities: [integrated Cyrus SASL](http://blogs.mafia-server.net/nur-bahnhof/2013/12/prosody-authentification-ldapactivedirectory/) support, add-on modules for dovecot or direct LDAP auth, ...)
    * written in Lua
    * must use system's TLS certs for c2s and s2s connections, see [documentation](https://prosody.im/doc/configure)
* Openfire (easy configuration/admin)
    * does not exist as a Debian package
    * requires Java
* Conferencing software like Jitmeet if feasible 

