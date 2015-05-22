# DNS settings for XMPP server

Supposing your domain is _domain.com_ and your server running at _caislean.domain.com_, add the following DNS entries for _domain.com_:

    _xmpp-client._tcp    IN    SRV    0 5 5222    caislean
    _xmpp-server._tcp    IN    SRV    0 5 5269    caislean

Theses settings will allow clients and servers to find your server for all accounts looking like _user@domain.com_.

The Prosody documentation provides extensive [explanations](https://prosody.im/doc/dns) on the DNS configuration.