|N|Question|Area|Answer|
|-|-|-|-|
|1|Что делает оператор === (три равно)? |Kotlin|=== сравнивает ссылки, == сравнивает структуру через a?.equals(b) ?: (b === null)|
|2|Ключевое слово Data перед определением класса. Что даёт? |Kotlin|data class хранит данные. Автоматически создаются функции equals()/hashCode() toString() copy() componentN()|
|3|Как и где используется ключевое слово object?|Kotlin|1. Anonymous inner classes (object: View.OnClickListener(){override OnCLick()}. <br>2. Object declaration - singleton of anonyoumos calss. <br>3. Companion object - singleton inner object for all instances of a class|
|4|Что даёт использование primary constructor при определении класса?|Kotlin|Проперти указанные в Primary Constructor могу использоваться в Init{} а так же для определения других свойств. Если primary constructor с параметрами по умолчанию, то JVM создает конструктор без параметров для совместимости с библиотеками типа Jackson or JPA|
|5|Во что компилируются функции с дефолтными аргументами?|Kotlin|if you declare a method with default values in Kotlin, the Kotlin compiler generates multiple methods in the Java byte code|
|6|Назовите основные компоненты Android. Почему они называются компонентами?|Android||
|7|Что означает аттрибут exported у компонента в манифесте?|Android||
|8|Чем отличаются друг от друга dp, sp и px dp или Density-independent Pixel?|Android||
|9|В чём отличие targetSdkVersion от minSdkVersion и compileSdkVersion?|Android||