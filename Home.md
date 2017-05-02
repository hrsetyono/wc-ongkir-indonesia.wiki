**REQUIREMENT**: PHP 5.6 and WooCommerce 3.0+

Add JNE, TIKI, POS, J&T, and RPX Shipping (Ongkos Kirim) to your WooCommerce shop. Requires **PRO License purchase** from RajaOngkir.com.

This plugin is free and provided as is. If you found a bug, please submit it [here](https://github.com/hrsetyono/wc-indo-shipping/issues).

## Table of Contents

1. [Installation](wiki#installation)
1. [Updating to v1](Updating-to-v1)
1. [Known Bug / Issue](wiki#know-bug--issue)
1. [Screenshot](wiki#screenshot)
1. [FAQ](Frequently-Asked-Questions)

## Installation

1. Go to `WooCommerce > Settings > Shipping`. Open "Indo Shipping" tab.

1. Set your API (License) Key and Save. You will find some new fields to set City origin and Services to use. **Note:** If the City dropdown is empty, press Save again.

1. Go to "Shipping Zones" tab and create one with only Indonesia as its region.

1. Click the plus (+) button and add "Indo Shipping".

Done! Now you can see the shipping cost in your Checkout page after filling out all fields.

## Known Bug / Issue

- This plugin only works if the "Ship To" field is only Indonesia.
- City and District field is located above Province. To change the order, [read here](Reorder-Fields)

## Screenshot

![Setting Page](http://cdn.setyono.net/indo-shipping/setting.jpg)

**SETTING PAGE** - After API connected, you can select the City origin (based on your Shop Location) and select which services you want.

-----

![Shipping Zone](http://cdn.setyono.net/indo-shipping/zone.jpg)

**SHIPPING ZONE** - Create 'Indonesia' region and set 'Indo Shipping' method.

-----

![Checkout Page](http://cdn.setyono.net/indo-shipping/checkout.jpg)

**CHECKOUT PAGE** - New City and District (*Kecamatan*) dropdown will be created. After filling all fields, the Shipping option will be shown.