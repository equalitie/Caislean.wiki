# Web hosting

* Lighttpd OR nginx OR apache (with server-appropriate security measures, removal of any information leaking headers)
    * done, as required for roundcube and others
    * take a look at [this](https://nealpoole.com/blog/2011/04/setting-up-php-fastcgi-and-nginx-dont-trust-the-tutorials-check-your-configuration/) security concern and other nginx [pitfalls](http://wiki.nginx.org/Pitfalls)
* php-fpm with per-site user/restrictions
    * should we have one distinct running instance of php-fpm for each PHP-requiring service (e.g. one for owncloud, one for roundcube, etc.) ?
* Extremely restricted PHP installation
    * review php.ini?
* MariaDB installation with per-site users 
    * MySQL already installed, as required by owncloud
* Wordpress auto-deployment (this could be a complex topic, open to further discussion, explanation)
    * See [hardening suggestions](https://codex.wordpress.org/Hardening_WordPress)
    * include LDAP authentication, with one of the following plugins (see also [this review](https://silkemeyer.net/openldap-with-wordpress)):
        * [Simple LDAP Login](https://wordpress.org/plugins/simple-ldap-login/) : no : does not support authentication through binding, and not updated since late 2013;
        * [Active Directory Integration](https://wordpress.org/plugins/active-directory-integration/) : no : recently updated but no binding either;
        * [authLDAP](https://wordpress.org/plugins/authldap/) : no : looks good at first glance, but it only searches for attribute `uid` (even though the settings give the impression it could be more flexible) and hence does not work if this attribute is not used;
        * [LDAP LRPM](https://wordpress.org/plugins/ldap-login-password-and-role-manager/) : no : it fails to pass the password correctly to the LDAP server if the password contains some special characters, which means passwords have to be artificially weakened (yes); also, when activated, it locks out users that are registered within the Wordpress database if they are not also in the LDAP directory;
        * [wpDirAuth](https://wordpress.org/plugins/wpdirauth/) : yes : it first lets Wordpress try to authenticate the user and then tries it itself against LDAP in case of failure.

# Documentation

See [dedicated page](Phase_5_documentation).