
### Print Int to binary string
```kotlin
fun Int.to32bitString(): String =
    this.toUInt().toString(radix=2).padStart(Int.SIZE_BITS, '0')

fun Byte.to8bitString(): String =
    this.toUByte().toString(radix=2).padStart(Byte.SIZE_BITS, '0').padStart(Int.SIZE_BITS, '-')
```