- [Basics](#basics)
  * [Primitive Data Types](#primitive-data-types)
  * [Visibility Modifiers](#visibility-modifiers)
  * [.equals() & .hashCode()](#equals-----hashcode--)
    + [.equals()](#equals--)
    + [.hashCode()](#hashcode--)
    + [Implementation for a custom class](#implementation-for-a-custom-class)
- [Misc](#misc)
    + [HashMap](#hashmap)

# Basics
<br>

## Primitive Data Types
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
   
## Visibility Modifiers
  
[Spec.](https://kotlinlang.org/docs/visibility-modifiers.html)
  
|Modifier| Java | Kotlin |
|-|-|-|
|_omitted_|inside a package (_package private_)|public|
|public|anywhere|anywhere _(can be omitted)_|
|protected|inside a sub class (_visible in outer class_) <br>inside a package|inside a sub class (_**not** visible in outer class_)|
|private|inside a class (_visible in outer class_)|inside a class (_**not** visible in outer class_)<br> inside a file|
|internal|n/a|inside a module|

<br>

## .equals() & .hashCode()
### .equals()

|Equality|Java|Kotlin|
|-|-|-|
|Referential|`==`|`===`|
|Structural|`.equals()`|`==` <br> `.equals()`|


In Kotlin there are two types of equality:
* Structural equality (`==` - a check for `equals()`: `a == b` is translated to `a?.equals(b) ?: (b === null)`)
* Referential equality (`===` - two references point to the same object)
<br>

```kotlin
/*  
Indicates whether some other object is "equal to" this one. Implementations must fulfil the following requirements:
  - Reflexive: for any non-null value x, x.equals(x) should return true.
  
  - Symmetric: for any non-null values x and y, x.equals(y) should return true if and only if y.equals(x) returns true.
  
  - Transitive: for any non-null values x, y, and z, if x.equals(y) returns true and y.equals(z) returns true, 
    then x.equals(z) should return true.
  
  - Consistent: for any non-null values x and y, multiple invocations of x.equals(y) consistently return true 
    or consistently return false, provided no information used in equals comparisons on the objects is modified.
  
  - Never equal to null: for any non-null value x, x.equals(null) should return false.
*/
public open operator fun equals(other: Any?): Boolean
```

Read more about [equality](https://kotlinlang.org/docs/equality.html) in Kotlin.

### .hashCode()

```kotlin

/**
 * Returns a hash code value for the object.  The general contract of `hashCode` is:
 *
 *  - Whenever it is invoked on the same object more than once, the `hashCode` method must 
 *    consistently return the same integer, provided no information used in `equals` comparisons on 
 *    the object is modified.
 *
 *  - If two objects are equal according to the `equals()` method, then calling the `hashCode` method 
 *    on each of the two objects must produce the same integer result.
 */
public open fun hashCode(): Int

```
  
### Implementation for a custom class

```kotlin
class User(val name: String, val age:String) {

    override fun equals(other: Any?): Boolean {
        if (other === this) return true
        return (other is User && name.equals(other.name) && age.equals(other.age))
    }

    override fun hashCode(): Int {
        return Objects.hash(name, age)
    }
}

```

where Objects.hashCode() is

```kotlin
    public static int hashCode(Object a[]) {
        if (a == null)
            return 0;

        int result = 1;

        for (Object element : a)
            result = 31 * result + (element == null ? 0 : element.hashCode());

        return result;
    }

```
<BR>

# Misc
### HashMap
Initial capacity: 2^4 (16)
  
payload: 0.75
  
threshold: 12
  
next capacity: 2^5 (32)
  

A tab index for a key's hash: tab[(n-1) & hash]
a tab element:
 - Node<K,V>, next
 - TreeNode

[put() source code](https://github.com/openjdk/jdk/blob/a37de62d9ddadf1490ee59bd03224e8cea70a75b/src/java.base/share/classes/java/util/HashMap.java#L631)
  
[get() source code](https://github.com/openjdk/jdk/blob/a37de62d9ddadf1490ee59bd03224e8cea70a75b/src/java.base/share/classes/java/util/HashMap.java#L573)




