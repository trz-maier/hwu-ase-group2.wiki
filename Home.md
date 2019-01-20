Application Outline and notes below:

# Models and relevant properties

## Item

Properties:
* id [uid]
* category [enum]
* name [String]
* price [float]

Methods:
* add()

## Order Item

Properties:
* customerId [String]
* timestamp [date]
* item: Item

Methods:


## Order

Properties:
* customerId [int]
* datetime [String]
* orderItems [ArrayList<OrderItem>]
* bill [Bill]

Methods:
* addOrderItem()

## Bill

Properties:
* subtotal [float]
* discount [float]
* total [float]

Methods:
* showBill [String]


# Classes

*//TODO: CRC for model classes*  
*//TODO: UML for all classes* 

# Program Flow

1. In `main` load pre-existing data from 
    1. `FileReader:loadItems`
    2. `Filereader:loadOrders`