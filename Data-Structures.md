## Inventory - TreeMap (key: itemId, value: Item object)
* keeps items sorted using the key (itemId: category+name)
* relatively quick to search
* adding and removing inventory items is expected to be rare

## Orders - HashMap (key: orderId, value: ArrayList of Order Items)
* easy to add new orders
* easy to search for orders
* iterating through orders only required at application exit
* keep the order in which items are added to the pending order
* easy to cycle through all items to calculate total and discount




