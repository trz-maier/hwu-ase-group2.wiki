Application Outline and notes below:

# Report notes

## About Use Case Diagram
`//TODO`
## About Sequence Diagram
`//TODO`
## About Class UML Diagram
The following assumptions were made in making the diagram:

* We are assuming that prices will not be changed for the items throughout the usage cycle, since that is not part of the requirements and would cause inconsistencies between generated reports of different time periods.
* For the `TreeMap` data structure, we will be assuming that items will be having an id with a name prefix along the lines of `<item_name><unique_id>` so as to provide both an alphabetically (pre)sorted list of items in the inventory, as well as efficient retrieval through their id being used as a key for the TreeMap. This further means that we do not expect item name's to be changed.
* The following objects are omitted from the UML diagram as their usage will be dependent on the implementation and each will be used as-needed.
  * Getter/Setter methods for classes
  * Data structures for internal, local variables in method implementations  