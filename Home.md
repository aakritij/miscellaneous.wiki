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