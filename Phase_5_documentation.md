# Setting up Wordpress

Assuming that your server is at `caislean.example.org`, connect to the following URL with your web browser after having push the relevant Wordpress Ansible recipes: https://caislean.example.org/wordpress/. Make sure you are using `https` and not `http`, as the information that you will input contains a login and a password.

You will be prompted for:

- a username: this user will have full privileges on the Wordpress installation
- a password associated with this username: make sure you choose a strong enough password
- your email address, to receive notifications from your Wordpress installation.

Fill this information and click the "Install Wordpress" button.

Wordpress will create its database tables and then let you sign in with the username and password you just entered.

# Allowing LDAP users into Wordpress

If you wish to allow the LDAP users to log into Wordpress, you may use the [simple LDAP login](https://wordpress.org/plugins/simple-ldap-login/installation/) plugin.

Install it from the Wordpress administration interface, from the Plugins menu.

# Keeping Wordpress up-to-date

Keeping Wordpress up-to-date is crucial for your server's security. Wordpress and its plugins can be updated directly from the web administration interface. Make sure you periodcally check that your installation is up-to-date.