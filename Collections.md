![Collection hierarchy ](https://docs.oracle.com/javase/tutorial/figures/collections/colls-coreInterfaces.gif)


![](http://pedrocardoso.eu/wp-content/uploads/2010/12/collectionsTable.png)


*HashMap* 
 * HashTable based Map implementation
 * No grantee of iteration order and it will change if more elements are added

*TreeMap*
 * Red-Black tree based NavigationMap implimentation
 * Sorted based on natural order(implements SortedMap) or as per provided comparator

*LinkedHashMap* 
 * LinkedList and Map based implementation
 * Sorted based on insertion order or last access order, uses a special constructor with arg boolean accessOrder,
true for access order, false for insertion order 