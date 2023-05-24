This is a common case when setting up a Multisite network. There are various reasons why this error happened, each with its own solution. We will discuss them one by one.

## Case #1 - Cloudflare SSL

If you are routing through Cloudflare, this can be the potential issue. Some shared hosts do not play well with the mixture of Cloudflare and WordPress Multisite.

In that case, try changing the SSL setting in Cloudflare from Full to Flexible like shown below:

![image](https://github.com/hrsetyono/wordpress/assets/3876541/a81d45cc-89a4-4669-aadb-7c4935b78e3b)

Wait a few minutes and see if the error is solved. If still the same, you need to install this plugin: [Flexible SSL for Cloudflare](https://wordpress.org/plugins/cloudflare-flexible-ssl/).

But how do you install it if you can't access the wp-admin?

1. Access `wp_options` table in the database.
1. Temporarily change `site_url` and `home_url` to use "http" instead of "https". Now you should be able to open wp-admin.
1. Install and activate the plugin.
1. Change back the `site_url` and `home_url` to use "https".
1. Done!

## Case #2 - Wrong HTAccess

The one suggested by WordPress might not work. Try this one instead:

```
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]

# add a trailing slash to /wp-admin
RewriteRule ^([_0-9a-zA-Z-]+/)?wp-admin$ $1wp-admin/ [R=301,L]

RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(wp-(content|admin|includes).*) $2 [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(.*\.php)$ $2 [L]
RewriteRule . index.php [L]
```

## Case #3 - Stuck Cookies

Try opening your website in Incognito mode. If it works, then it's a Cookie problem.

To solve it, add this to `wp-config.php`:

```php
define('ADMIN_COOKIE_PATH', '/');
define('COOKIE_DOMAIN', '');
define('COOKIEPATH', '');
define('SITECOOKIEPATH', '');
```