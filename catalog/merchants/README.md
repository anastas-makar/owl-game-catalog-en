# Merchants

Each JSON file describes one merchant character.

General catalog rules are in [`catalog/README.md`](../README.md).

## How merchants work

A traveling merchant appears in the game every two or three days.
The player can buy game items from the merchant at prices set by that merchant.
These prices are configured in `pricePolicy`.
Prices are in diamonds, the main in-game currency.
The first purchase costs `firstPrice`; each subsequent purchase costs `increasePerPurchase` more.
When the player leaves the merchant's shop, the merchant disappears and the price resets.
If the same merchant appears again later, the first purchase costs `firstPrice` again.
The merchant's assortment is generated anew each time they appear.
Purchased items are added to the player's inventory. The merchant's prices do not affect the cost of building or placing items.
For example, a player might buy a conservatory from the merchant for 100 diamonds, even though building it in a city costs 1,600 diamonds.
A chair might cost 200 diamonds from the merchant, even though placing it costs 10 diamonds.

## Merchant fields

```json
{
  "templateId": "wandering-herbalist",
  "name": "Wandering Herbalist",
  "description": "The herbalist offers unusual plants, curiosities, and recipes.",
  "previewDescription": "The wandering herbalist has arrived",
  "sourceImageUrl": "https://example.org/wandering-herbalist.webp",
  "availableProductTypes": ["PLANTS", "RECIPES", "GARDEN_ITEMS"],
  "pricePolicy": {
    "firstPrice": 100,
    "increasePerPurchase": 50
  }
}
```

### `templateId`

A required, stable identifier in kebab-case. The filename must match it.

### `name`, `description`, and `previewDescription`

All three fields are required in each merchant entry. `name` and `description` are used in the shop. `previewDescription` is shown in the merchant's short arrival notice.

### Image

Specify the image using `imageKey` or a temporary `sourceImageUrl`, following the general catalog rules. Strict validation before publication requires an image: `imageKey` must be set, and the file must exist in S3 with the corresponding MIME type.

### `availableProductTypes`

This field specifies which product categories the merchant can offer:

* `BUILDINGS` — buildings;
* `MAPS` — maps;
* `LOCATIONS` — locations;
* `GARDEN_ITEMS` — garden items;
* `PLANTS` — plants;
* `RECIPES` — recipes;
* `FURNITURE` — furniture.

If the field is omitted or set to `null`, the merchant can offer items from every category. An empty list, unknown values, and duplicate values are invalid. For a restricted set of categories, the assortment is distributed evenly across them, with a target total of up to 21 items. If the field is omitted or `null`, the current per-category quantities are preserved.

### `pricePolicy`

This object and both of its fields are required:

* `firstPrice` — the price of the first purchase;
* `increasePerPurchase` — the price increase after each purchase.

Both values must be non-negative integers. Zero is allowed.
