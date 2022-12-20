# Primitive Data Types
**Java** has primitive data types (byte, int, char, double, ...) and Wrapper Classes (Byte, Integer, Character, Double, ...).
  
**Kotlin** has Classes extended from Number which are stored on JVM as data primitives (byte, int, char, double, ...).
  
 - No implicit conversions:

```kotlin
        int.toUInt()
        int.toByte() // takes first 8 bits
        int.toChar()
        int.toString()
        int.toFloat()
        int.toDouble()

```  
 - (Kotlin) `IntArray` <-> `int[]` (Java)
  
 - (Kotlin) `Array<Int>` <-> `Integer[]` (Java)
  
 - `Int` vs `Integer`:

```kotlin
        var int: Int = 10
        var integer: Integer = 20 as Integer
        int = integer.toInt()
        integer = int as Integer
        integer = Integer(2) // Depricated
```

 - A nullable number reference such as `Int?` is boxed in Java classes `Integer`, `Double`, ...
  
 - Nullable references to the same number can refer to different objects (due to JVM optimization).

<br> 
   
# Visibility Modifiers
  
[Spec.](https://kotlinlang.org/docs/visibility-modifiers.html)
  
|Modifier| Java | Kotlin |
|-|-|-|
|_omitted_|inside a package (_package private_)|public|
|public|anywhere|anywhere _(can be omitted)_|
|protected|inside a sub class (_visible in outer class_) <br>inside a package|inside a sub class (_**not** visible in outer class_)|
|private|inside a class (_visible in outer class_)|inside a class (_**not** visible in outer class_)<br> inside a file|
|internal|n/a|inside a module|


