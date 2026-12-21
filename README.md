# [![Monext Logo](doc/logo-monext.svg)](https://www.monext.fr/)

# Monext Prestashop Plugin

----

## Table of Content

* [Overview](#overview)
* [Features](#features)
* [Installation](#installation)
    * [Requirements](#requirements)
    * [Installation process](#installation-process)
* [Configuration](#configuration)
* [Additional resources for developers](#additional-resources-for-developers)
* [License](#license)
* [Contact and support](#contact-and-support)

## Overview

This plugin allows you to use the Monext payment system with a Prestashop ecommerce application.

## Features

This plugin integrate with native Prestashop orders' workflow and provides the following features:
It allows you to:
* Embedded Payment / Integrated Checkout.
* Hosted Payment Page / Redirect.
* Cancel payments.
* Refund payments.
* One-click payment with a digital wallet.
* Payment in installments and Subscription payment.
* Smartdisplay.
* Customize the Pay button.
* Local, European and international payment methods.

### Payment Integration Modes

The Monext PrestaShop plugin supports two payment integration modes:

* Embedded Payment (InShop / Integrated Checkout): Customers complete their payments directly within the merchant's PrestaShop checkout, without being redirected to an external payment page.
* Hosted Payment Page (Redirect): Customers complete their payments on a secure payment page hosted by Monext.

### Supported payment methods

This plugin supports the several payment methods.
You can also check [our documentation](https://docs.monext.fr/display/DT/Payment+Method) for more information about other supported payment methods.

## Installation

### Requirements

* Prestashop 8 and Prestashop 9.x.
* Php 8.4
* This extension has a dependency with  <a href="https://github.com/PaylineByMonext/payline-php-sdk">payline-php-sdk</a>, make sure your environment is compliant

If you already use 1.7.* version of our module, uninstall it (save your access key before that)</li>

### Installation process

See https://addons.prestashop.com/fr/content/21-howto

Manual process
* Download the zip packaged module monext-prestashop-x.x.x.zip from [Releases screen](https://github.com/Monext/monext-prestashop/releases)</li>
* Upload downloaded package into the module manager screen in Prestashop back office.


## Configuration

Here are the main configuration fields for the payment method:

1. Configuration
    * Merchant ID
    * Access key
    * Environment
        * Homologation for debug and test purpose.
        * Production for real payment.
    * Point of sell
  
![Screenshot showing payment method configuration in backoffice](doc/config.png)

2. Web payment
    * Title
    * Sub-title
    * Payment action
    * UX experience

![Screenshot showing payment method configuration in backoffice](doc/config_simple.png)

3. Contracts

![Screenshot showing payment method configuration in backoffice](doc/config_contract.png)

## Additional resources for developers

To learn more about how the API used by the plugin and how to modify or use Prestashop with it to fit your needs:
* [Prestashop Plugin Monext documentation](https://docs.monext.fr/spaces/DT/pages/941398824/Plugin+Prestashop)
* [Monext API documentation](https://api-docs.retail.monext.com/reference/getting-started-with-your-api)
* [Prestashop developer documentation](https://devdocs.prestashop-project.org/)

## License

This plugin's source code is completely free and released under the terms of the MIT license.


## Known limitation

* In PrestaShop back office, refund amounts entered above the calculated maximum (quantity × unit price) may be silently adjusted by PrestaShop itself, independent of this module.

## Contact and support

If you want to contact us, the best way is through [this page on our website](https://www.monext.fr/gardons-le-contact) and send us your question(s).

We guarantee that we answer as soon as we can!

If you need support you can also directly check our FAQ section and contact us [on the support page](https://support.payline.com/hc/fr).

## Disclaimer

Support is provided exclusively for the standard version of the plugin, without any custom modifications.
Before reporting an issue, please ensure that it can be reproduced on a clean PrestaShop installation. This verification helps identify whether the problem originates from the plugin itself or from external factors, such as custom developments or third-party modules.

