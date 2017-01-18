Welcome to the miscellaneous wiki!
Here is my studies ..ye ye ye!!

**# Core Java**
* Final vs Immutable
Final : Reference can't be changed. 
Immutable : Actual object after creation can not be changed but reference can be changed.

> ex : 
> final String name = "John";
> name = "Sam";
> I will get a compiler error

> Immutable:
> String name = "John";
> name = "Sam"; 
> it works.

* Static and SerialversionUID in serialization

> serialVersionUID is a special static variable used by the serialization and deserialization process, to verify that a local class is compatible with the class used to serialize an object. It's not just a **static variable as others, which are definitely not serialized.**

> When an object of a class is serialized, the class name and serial version UID are written to the stream of bytes. When it's deserialized, the JVM checks if the serial version UID read from the stream of bytes is the same as the one of the local class. If they're not, it doesn't even try to deserialize the object, because it knows the classes are incompatible.

* Static and Transient in Serialization

      * Static and Transient both are ignored while serialization but they have different meaning
      * Static variables value can be stored while serializing if the same is provided while initialization.
      * If variable is defined as Static and Transient both, than static modifier will govern the behavior of variable and not Transient.
      [Ref](http://javabeginnerstutorial.com/core-java-tutorial/transient-vs-static-variable-java/)

* Serialization with inheritance

      * Case 1 - Parent implements Serializable but Child not
      Can be done and child's state will also be saved as its inheriting serialization with parent
      * Case 2 - Child implements Serializable but Parent not
      Possible. As Object class in java doesn't implement Serializable. 
      RULE : Parent should have no-arg constructor that will be called during deserialization and default value if given will be assigned.
[Ref](http://learnfromexamples.com/java-serialization-with-inheritance/)

* Initialization on Demand: Thread Safe Singleton

> private static class InstanceHolder {
>     private static final YourObject instance = new YourObject();
> }

> public static YourObject getInstance() {
>     return InstanceHolder.instance;
> }

* Final, Finally and Finalize
[final/finally/finalize](http://stackoverflow.com/questions/7814688/in-java-what-purpose-do-the-keywords-final-finally-and-finalize-fulfil)

* The try-with-resources statement

> The try-with-resources statement is a try statement that declares one or more resources. A resource is an object that must be closed after the program is finished with it. The try-with-resources statement ensures that each resource is closed at the end of the statement. Any object that implements java.lang.AutoCloseable, which includes all objects which implement java.io.Closeable, can be used as a resource.

[try-with-resources](http://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)

* Lock interface - 
        
        * Biggest advantage of Locks over implicit locks is ability to backout of an attempt to acquire a lock	
	* Methods :
	lock(), tryLock(), lockInterruptibly(), tryLock(long time, TimeUnit unit), unlock()
	* Only one thread can own a lock object at a time
	* replacement for synchronized methods and statements	
	* more flexible way to acquire locks(lock-chaining etc) 
	* provides controlled methodology to acquire/release locks 
	* non blocking attempt to acquire locks
	* lock(), unlock(), tryLock(), lockInterruptible() methos
* Condition -
	* replacement to object monitor methods(wait/notify/notifyAll)
	* Deadlock can be solved by implimenting Lock and using tryLock method

* Executors
  In large scale applications, separating thread creation and management from rest of application is known as Executors

3 types are executers in java.util.concurrent package
   
       1. Executer - execute method - e.execute(r)
       2. ExecuterService - supports callable(advanced runnable which returns future)
       3. ScheduledExecuterService - 

Interface Callable<V>
	Callable is a Functional Interface, which means it shall have exactly one abstract method(call throws Exception).

Callable returns a result and throws an exception.

	public @interface FunctionalInterface

	instances of functional interface can be created by lambda expressions, method references or constructor references

* Callable vs Runnable

> Both are designed for classes whose instances are potentially executed by another thread.

> Main difference is Callable returns a result and throws an Exception.

* ConcurrentHashMap

       * ThreadSafe HashMap which allows multiple reads and write without blocking.
       * A hash table supporting full concurrency of retrievals and adjustable expected concurrency for updates. 
       * The allowed concurrency among update operations is guided by the optional concurrencyLevel constructor argument (default 16), which is used as a hint for internal sizing.

       [ConcurrentHashMap Docs](https://docs.oracle.com/javase/7/docs/api/java/util/concurrent/ConcurrentHashMap.html)
       * ConcurrentHashMap vs SynchronizedHashMap vs HashMap

              * ConcurrentHashMap : Efficient but not guarantee consistency as it doesn't lock table.
              * SynchronizedMap : Not Efficient as it locks complete HashTable but consistent. 

> ╔═══════════════╦═══════════════════╦═══════════════════╦═════════════════════╗
> ║   Property    ║     HashMap       ║    Hashtable      ║  ConcurrentHashMap  ║
> ╠═══════════════╬═══════════════════╬═══════════════════╩═════════════════════╣ 
> ║      Null     ║     allowed       ║              not allowed                ║
> ║  values/keys  ║                   ║                                         ║
> ╠═══════════════╬═══════════════════╬═════════════════════════════════════════╣
> ║Is thread-safe ║       no          ║                  yes                    ║
> ╠═══════════════╬═══════════════════╬═══════════════════╦═════════════════════╣
> ║     Lock      ║       not         ║ locks the whole   ║ locks the portion   ║        
> ║  mechanism    ║    applicable     ║       map         ║                     ║ 
> ╠═══════════════╬═══════════════════╩═══════════════════╬═════════════════════╣
> ║   Iterator    ║               fail-fast               ║       fail-safe     ║ 
> ╚═══════════════╩═══════════════════════════════════════╩═════════════════════╝

        