
[LinearLayout guide1](https://developer.alexanderklimov.ru/android/layout/linearlayout.php)<br>
[Основы создания интерфейса на xml](https://metanit.com/java/android/3.1.php)






1. "0dp"

Well, height or width when set to "0dp", are mostly used in combination with "weight". e.g. you want to fill all the available space for height:

```kotlin
android:layout_height = "0dp"
android:layout_weight = "1.0"
```

2. [Difference between onCreateView and onViewCreated in Fragment](https://stackoverflow.com/questions/25119090/difference-between-oncreateview-and-onviewcreated-in-fragment)

You should inflate your layout in `onCreateView` but shouldn't initialize other views using `findViewById` in `onCreateView`. 

Called immediately after onCreateView(android.view.LayoutInflater, android.view.ViewGroup, android.os.Bundle) has returned, but before any saved state has been restored in to the view. This gives subclasses a chance to initialize themselves once they know their view hierarchy has been completely created. The fragment's view hierarchy is not however attached to its parent at this point.



