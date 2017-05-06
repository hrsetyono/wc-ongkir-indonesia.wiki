If the shipping cost isn't shown in Checkout, one of these steps below will help figuring out the cause:

1. Change theme to STOREFRONT, if it's working here, then the issue is on your theme.

1. Disable all plugins except WooCommerce and this one.

1. Check whether your server support CURL. In **functions.php**, add `phpinfo()` and refresh your site. See the supported module for **php_curl** or similar.

1. Is your server HTTPS? We have got report on bug with HTTPS. Since I don't have access to HTTPS server, we need your help on debugging this. :(