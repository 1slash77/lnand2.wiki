
### Print Int to binary string
```kotlin
fun Int.to32bitString(): String =
    this.toUInt().toString(radix=2).padStart(Int.SIZE_BITS, '0')

fun Byte.to8bitString(): String =
    this.toUByte().toString(radix=2).padStart(Byte.SIZE_BITS, '0').padStart(Int.SIZE_BITS, '-')
```
  
### with()

```kotlin
class A(val p1: Int, val p2:String)

val a = A()
with(a) {
    println(p1)
    println(p2)
}

```

## Formating

```kotlin
val formattedTip = NumberFormat.getCurrencyInstance().format(tip)

```