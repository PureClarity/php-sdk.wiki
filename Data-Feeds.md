Data Feed classes reside in the PureClarity\Api\Feed\Type namespace and each feed type has it's own class

* PureClarity\Api\Feed\Type\Brand
* PureClarity\Api\Feed\Type\Category
* PureClarity\Api\Feed\Type\Order
* PureClarity\Api\Feed\Type\Product
* PureClarity\Api\Feed\Type\User

Each feed class builds a json string of the data provided to it and sends it to PureClarity's feed endpoints in manageable chunks of data.

## Usage

To use a feed class, you need to instantiate the class, passing the account details:

```
$feed = new \PureClarity\Api\Feed\Type\Product($accessKey, $secretKey, $region);
```

| Param      | Type | Description |
| ----------- | ----------- | ----------- |
| $accessKey | string | PureClarity Account access key |
| $secretKey | string | PureClarity Account secret key |
| $region | integer | PureClarity Region |

Then once you've instanciated the class, there are 2 functions you need to call:

| Function name | Purpose |
| ----------- | ----------- |
| start | Builds the start of the json file to be sent |
| append | appends a row of data to the feed, converting it to json and sending to PureClarity in chunks as needed |
| end | builds the end of the feed file, and sends all remaining data |

**Example:**

```
$feedData = <data pulled from your system>

$feed = new \PureClarity\Api\Feed\Type\Product($accessKey, $secretKey, $region);

$feed->start();

foreach ($feedData as $row) {
    $feed->append($row);
}

$feed->end();
```

## Data format

Each Data feed has fields that are required, see individual pages for more details

The following array keys must be present:

| Key      | Description |
| ----------- | ----------- |
| Id | Product ID |
| Title | Product Name/Title |
| Categories | Array of category ids the product is in (can be empty, but key must be present) |
| Link | URL of the product |
| Image | URL of the product image (can be empty, but key must be present) |
| Prices | array pf price data |

For specific formatting of the above fields, and further field you can add, see the [product feed documentation](https://pureclarity.stoplight.io/docs/bespoke-docs/docs/6.%20Data%20Feeds/product.v1.json)

