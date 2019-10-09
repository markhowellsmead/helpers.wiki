### Log out all current users

By resetting the _salt_ variables in the _wp_config.php_ file, all current users will be logged out when they next request a page. This is because the validity of the login cookie is checked against an algorithm which uses the _salt_ values.

### More

* [WordPress Salt](https://ithemes.com/security/wordpress-salt/)
* https://wordpress.org/plugins/wp-maintenance-mode/
* https://wordpress.org/plugins/remove-dashboard-access-for-non-admins/