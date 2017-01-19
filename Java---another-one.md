**Loops Vs Iterator**
   * foreach - best in performance, possible for everything
   * for - works only with index based collections. not possbile for sets.
   * Iterator - Use only for its special functionalities like 
     * Can remove values while iterating
     * Good with linkedlist and set
     * but very dangerous for type casting

**String vs StringBuffer vs StringBuilder**
               
|            |   String    |    StringBuffer   |    StringBuilder   |
| ---------- | ----------  |  ---------------- | ------------------ |       
|mutable     |     No      |        Yes        |         Yes        |
|ThreadSafe  |     Yes     |        Yes        |         No         |
|Storage     | String Pool |        Heap       |        Heap        |
|Performance |    Fast     |     Very Slow     |        Fast        |