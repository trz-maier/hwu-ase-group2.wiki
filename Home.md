Application Outline and notes below:

# Models and relevant properties

## Item

Properties:
* id [string]
* name [string]
* category [enum]
* price [double]

Methods:
* add()

## Order

Properties:
* customerId [int]
* datetime [String]
* itemId [string]
* itemName [string]
* itemCategory [enum]
* itemPrice [double]

Methods:
* add()

## Cart

Properties:
* orderId [int]
* customerId [int]
* cartDiscount [double]
* cartTotal [double]

Methods:
* calcDiscount()
* calcTotal()
* add()


# Classes

*//TODO: CRC for model classes*  
*//TODO: UML for all classes* 

# Program Flow

1. In `main` load pre-existing data from 
    1. `FileReader:loadItems`
    2. `Filereader:loadOrders`