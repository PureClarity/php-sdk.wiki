# PureClarity PHP SDK

## Requirements

* PHP 7.0+
* PHP json extension
* PHP curl extension

## Installation

### Manual download

You can download the SDK from the [releases page](https://github.com/PureClarity/php-sdk/releases) on github.

Then when you've extracted the files into your project, make sure you include the autoloader

`require_once <path/to/pureclarity/php-sdk/> . 'src/autoload.php';`

### Composer

If your project supports composers, then you can install the PHP SDK using composer require:

`composer require pureclarity/php-sdk`

## Overview

The PureClarity PHP SDK allows you to integrate with PureClarity without having to write 

The following actions are covered by this SDK:

### Accounts

* Signup - Creation PureClarity Accounts 
* Validation - Validation of exiting PureClarity accounts
* Delete - Deletion of PureClarity Accounts

### Data feeds

* Product
* Category
* Brand
* Order
* User

### Deltas

* Product
* User

### Information

* Feedback
* Dashboard information
* Next Steps

### Utility

* Supported Region List
* Supported Timezone list
* Endpoint URL list

## Support

Please contact support@pureclarity.com with any issues you have using the SDK.


