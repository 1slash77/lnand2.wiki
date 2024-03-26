
[LinearLayout guide1](https://developer.alexanderklimov.ru/android/layout/linearlayout.php)






1. "0dp"

Well, height or width when set to "0dp", are mostly used in combination with "weight". e.g. you want to fill all the available space for height:

```kotlin
android:layout_height = "0dp"
android:layout_weight = "1.0"
```