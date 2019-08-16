Fires whenever you view an item's listings on the market board. Contains up to 10 listings - more packets are sent if there are more than 10 listings.
# Structure Overview
```
{
    itemID: number,
    qualities: Array,
    materiaCounts: Array,
    materia: Array,
    prices: Array,
    quantities: Array,
    totals: Array,
    cities: Array,
    retainers: Array
}
```
### Structure properties
All arrays are indexed by listing number from top to bottom.
* `itemID` - The ID of the item that listings are being shown for.
* `qualities` - An array containing `1 | 0` whether or not the item is high-quality.
* `materiaCounts` - An array containing the number of materia on the item.
* `materia` - An array containing the materia on the item.
* `prices` - An array containing the price per unit of the item.
* `quantities` - An array containing the quantity of the item being sold.
* `totals` - An array containing the price per unit multipled by the number of units.
* `cities` - An array containing the city of the retainer.
* `retainers` - An array containing the selling retainer's name.