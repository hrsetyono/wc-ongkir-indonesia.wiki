By default the field order is unsuitable for Indonesia because the City and District is located above the Province. To move the fields, put this snippet in **functions.php**:

```php
add_filter('woocommerce_default_address_fields', 'my_reorder_fields');
function my_reorder_fields($fields) {
  $fields['state']['priority'] = 42;
  $fields['city']['priority'] = 44;
  $fields['postcode']['priority'] = 46;

  return $fields;
}
```