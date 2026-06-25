[Grubhub Restaurants Menus Delivery Prices](https://apify.com/fortuitous_pirate/grubhub-restaurants-menus-delivery-prices?fpr=data)

# Grubhub - Restaurants, Menus, Delivery Fees & Ratings

## Overview

Scrape Grubhub restaurant data: names, ratings, cuisines, delivery times, delivery fees, and full menu items with prices. Search by city/location. Restaurants, Menus, Delivery Fees & Ratings.

## Features

- Search by keywords to find specific results
- Filter results by category or type
- Export data in JSON, CSV, or Excel formats
- Includes ratings and review data
- Captures pricing information
- Includes location and address data

## Use Cases

- **Monitor** - Monitor competitor menu prices and offerings
- **Aggregate** - Aggregate restaurant data for food delivery platforms
- **Track** - Track menu changes and seasonal offerings across chains
- **Build** - Build restaurant databases for market research and analytics

## Input Parameters

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| `location` | string **(required)** | City/area in format 'state-city' (e.g., 'ny-manhattan', 'ca-los-angeles', 'il... | `ny-manhattan` |
| `cuisine` | string | Filter by cuisine type (optional) |  |
| `maxRestaurants` | integer **(required)** | Maximum number of restaurants to scrape | `50` |
| `includeMenu` | boolean | Scrape individual restaurant pages to extract full menu with prices. Slower b... | false |
| `proxyConfiguration` | object | Proxy settings for the scraper | `{...}` |

## Output Example

Each result contains structured data like this:

```
{
  "name": "Grubhub Sample Item",
  "rating": 4.5,
  "reviewCount": 127,
  "cuisines": "Sample cuisines",
  "deliveryFee": "Sample deliveryFee",
  "deliveryTime": "Sample deliveryTime",
  "address": "123 Main St",
  "url": "https://example.com/item/12345"
}
```

## Pricing

This actor uses pay-per-result pricing:

- **$0.001** per result
- **$1.00** per 1,000 results

No monthly fees. You only pay for what you scrape. [Apify Free plan](https://apify.com/pricing) includes $5/month in platform credits.

## How to Run

### Apify Console

1. Go to the [Grubhub - Restaurants, Menus, Delivery Fees & Ratings](https://apify.com/fortuitous_pirate/grubhub-restaurants-menus-delivery-prices) actor page
2. Configure your input parameters
3. Click **Start** and wait for the results
4. Download data in JSON, CSV, or Excel format

### API

```
curl -X POST "https://api.apify.com/v2/acts/fortuitous_pirate~grubhub-restaurants-menus-delivery-prices/runs?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 10}'
```

### Python SDK

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("fortuitous_pirate/grubhub-restaurants-menus-delivery-prices").call(
    run_input={"maxItems": 10}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Integration

Connect Grubhub - Restaurants, Menus, Delivery Fees & Ratings with your existing tools and workflows:

- **API access** - Programmatic access via [Apify API](https://docs.apify.com/api/v2)
- **Webhooks** - Get notified when scraping completes
- **Scheduling** - Set up recurring runs on any schedule
- **Zapier / Make** - Connect with 5,000+ apps via [Apify integrations](https://apify.com/integrations)
- **Python / Node.js SDKs** - Native client libraries for easy integration