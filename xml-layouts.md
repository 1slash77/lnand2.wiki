[Is there a difference between `;` and `&&` and `|`? [duplicate]](https://unix.stackexchange.com/questions/159489/is-there-a-difference-between-and-and)
<br>
[cs.android.com android-mainline-12.0.0_r68](https://cs.android.com/android/platform/superproject/+/android-mainline-12.0.0_r68:)
<br>

[LinearLayout guide1](https://developer.alexanderklimov.ru/android/layout/linearlayout.php)<br>
[Основы создания интерфейса на xml](https://metanit.com/java/android/3.1.php)<br>
<br>
[What's the difference between android:height and android:layout_height?](https://stackoverflow.com/questions/17391055/whats-the-difference-between-androidheight-and-androidlayout-height)
<br>
[Maximum width and height for ImageView in Android](https://stackoverflow.com/questions/4270394/maximum-width-and-height-for-imageview-in-android)
<br>
[how to make a view grow to fill available space?](https://stackoverflow.com/questions/5406092/android-how-to-make-a-view-grow-to-fill-available-space)
<br>
[How to set width/height for any widget through Theme in Android](https://stackoverflow.com/questions/7329986/how-to-set-width-height-for-any-widget-through-theme-in-android)
<br>
[Custom button in Android using XML Styles](https://stackoverflow.com/questions/18507351/how-to-create-custom-button-in-android-using-xml-styles)
<br>
[Add custom tile to QS](https://www.figma.com/file/H4o0dwkQDFvoNJ0ZbXz3OY/AOSP?type=design&node-id=666-48047&mode=design&t=p3MmEmwVRlTHtTKb-0)


```
System.out.println(String.format("0x%08X", 1));
String str = String.format("%,d", no);
```








1. "0dp"

Well, height or width when set to "0dp", are mostly used in combination with "weight". e.g. you want to fill all the available space for height:

```kotlin
android:layout_height = "0dp"
android:layout_weight = "1.0"
```

2. [Difference between onCreateView and onViewCreated in Fragment](https://stackoverflow.com/questions/25119090/difference-between-oncreateview-and-onviewcreated-in-fragment)

You should inflate your layout in `onCreateView` but shouldn't initialize other views using `findViewById` in `onCreateView`. 

Called immediately after onCreateView(android.view.LayoutInflater, android.view.ViewGroup, android.os.Bundle) has returned, but before any saved state has been restored in to the view. This gives subclasses a chance to initialize themselves once they know their view hierarchy has been completely created. The fragment's view hierarchy is not however attached to its parent at this point.



