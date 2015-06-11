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
    * include [LDAP authentication](https://wordpress.org/plugins/simple-ldap-login/installation/) ?

# Documentation

See [dedicated page](Phase_5_documentation).