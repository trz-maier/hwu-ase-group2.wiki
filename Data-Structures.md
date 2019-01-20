## Inventory - TreeMap (key: itemId, value: Item object)
* keeps items sorted using the key (itemId: category+name)
* relatively quick to search
* adding and removing inventory items is expected to be rare

## Orders - ArrayList of Order objects
* keeps orders sorted in the order they are added
* easy to add new orders
* iterating through orders only required at application exit

## OrderItems - ArrayList of Item objects
- keeps order items in the order they were added
- easy to add a new item to the end of the list
- easy to access and remove items by index