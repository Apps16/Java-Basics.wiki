# String pool
String pool is a special storage area in Java Heap. 
When a String is created and if it already exists in the pool, the reference of the existing pool is returned, instead of creating a new object and returning a new object and returning its reference.

For example: if we create a String with a value "newString", then it will see if already exists in the String pool, it it exists, it will return that rather than creating a new string and return its reference. If we change the value of a String, the value at the reference is not changed, rather the reference is changed to point to the particular string. 

If string is not immutable, changing the string would affect the other strings that point to that reference.