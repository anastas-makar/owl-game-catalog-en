# Merchants

Each JSON file describes one merchant character.

General catalog rules are documented in [`catalog/README.md`](../README.md).

## How merchants work

A wandering merchant appears in the game every two or three days. The player can buy game items from them for a price set by that merchant. The price is defined in `pricePolicy` and is paid in diamonds, the game's primary currency.

The first purchase costs `firstPrice`. Each subsequent purchase costs `increasePerPurchase` more. When the player leaves the merchant's shop, that appearance ends and the price resets. If the same merchant character appears again later, the first-purchase price is `firstPrice` again. The assortment may be different on each appearance.

Purchased items are added to the player's inventory. The merchant's price does not affect the cost of building or placing an item. For example, a conservatory might cost 100 diamonds at the merchant's shop while building it in the town costs 1,600 diamonds. A chair might cost 200 diamonds at the shop while placing it costs 10 diamonds.

## Merchant fields

```json
{
  "templateId": "wandering-herbalist",
  "name": "Wandering Herbalist",
  "description": "The herbalist offers unusual plants, curiosities, and recipes.",
  "previewDescription": "A wandering herbalist has arrived.",
  "imageKey": "merchants/wandering-herbalist.webp",
  "availableProductTypes": ["PLANTS", "RECIPES", "GARDEN_ITEMS"],
  "pricePolicy": {
    "firstPrice": 100,
    "increasePerPurchase": 50
  }
}
```

### `templateId`

A required, stable identifier in kebab-case. The file name must match it. A `templateId` identifies the merchant character; the same character may appear more than once.

### `name`, `description`, and `previewDescription`

All three fields are required. `name` and `description` are shown in the shop. `previewDescription` is used in the brief merchant announcement.

### Image

Provide an image using `imageKey` or a temporary `sourceImageUrl`, following the general catalog rules. Strict validation before publication requires an `imageKey`; the referenced file must exist in S3 and have the matching MIME type.

### `availableProductTypes`

This field lists the product categories a merchant may offer:

* `BUILDINGS` — buildings;
* `MAPS` — maps;
* `LOCATIONS` — locations;
* `GARDEN_ITEMS` — garden items;
* `PLANTS` — plants;
* `RECIPES` — recipes;
* `FURNITURE` — furniture.

If the field is omitted or set to `null`, the merchant may offer products from every category. An empty list, duplicate values, and unknown values are not allowed. When only some categories are available, the assortment is divided evenly among them, with a target total of up to 21 items. If the field is omitted, the current per-category quantities are preserved.

### `pricePolicy`

A required object with two required fields:

* `firstPrice` — the price of the first purchase;
* `increasePerPurchase` — how much the price increases after each purchase.

Both values must be non-negative integers. Zero is allowed.
