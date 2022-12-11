[[Areas to learn]](https://github.com/1slash77/lnand2/wiki/Areas-to-learn)
  
|N|Question|Area|Answer|
|-|-|-|-|
|1|Что делает оператор === (три равно)? |Kotlin|=== сравнивает ссылки, == сравнивает структуру через a?.equals(b) ?: (b === null)|
|2|Ключевое слово Data перед определением класса. Что даёт? |Kotlin|data class хранит данные. Автоматически создаются функции equals()/hashCode() toString() copy() componentN()|
|3|Как и где используется ключевое слово object?|Kotlin|1. Anonymous inner classes (object: View.OnClickListener(){override OnCLick()}. <br> 2. Object declaration - singleton of anonyoumos calss. <br> 3. Companion object - singleton inner object for all instances of a class|
|4|Что даёт использование primary constructor при определении класса?|Kotlin|Проперти указанные в Primary Constructor могу использоваться в Init{} а так же для определения других свойств. Если primary constructor с параметрами по умолчанию, то JVM создает конструктор без параметров для совместимости с библиотеками типа Jackson or JPA|
|5|Во что компилируются функции с дефолтными аргументами?|Kotlin|if you declare a method with default values in Kotlin, the Kotlin compiler generates multiple methods in the Java byte code|
|6|Назовите основные компоненты Android. Почему они называются компонентами?|Android|- Activities <br> - Services <br> - Broadcast receivers <br> - Content providers  <br> Bulding blocks of an app. Entry points for a user and a system.|
|7|Что означает аттрибут exported у компонента в манифесте?|Android|true - этот компонент может быть вызван извне приложения|
|8|Чем отличаются друг от друга dp, sp и px dp или Density-independent Pixel?|Android|dpi - Dots Per Inch <br> pt - 1/72 of an inch <br> 1dp - one pixel on 160dpi screen <br> sp - Scaleable Pixel like the dp unit, but it is also scaled by the user's font size preference. <br> px = dp * (dpi / 160)|
|9|В чём отличие targetSdkVersion от minSdkVersion и compileSdkVersion?|Android|- min sdk ver - earliest sdk ver that you app can run on <br> - compile sdk ver - this version will be used for compiling <br> - targer sdk ver - a version of android your app is target to be launched|
|10|Кастомные вьюхи в Android. Нужно учить жизненный цикл, основные методы по отрисовке.|Android||
|11|Типы ссылок в Java/Kotlin. Нет опыта работы с ними, а надо бы :)|Kotlin||
|12|Как работает связка Handler - Looper - MessageQueue? Для каких целей применяется.|Android||
|13|Работа с примитивами и обертками. Как происходит конвертация между int и Integer и другими аналогами.|Kotlin|[Primitive Data Types](https://github.com/1slash77/lnand2/wiki/Basics-(Kotlin-vs-Java)#primitive-data-types)|
|14|Повторить модификаторы доступа в Java и Kotlin. Чем отличается internal от package-private?|Kotlin|[Kotlin vs Java](https://github.com/1slash77/lnand2/wiki/Visibility-Modifiers#kotlin-vs-java)|
|15|Способы синхронизации потоков и атомарный доступ до переменных в многопоточном окружении.|Kotlin||
|16|Паттерны проектирования повторить. Абстрактная фабрика, Итератор. Чем отличается Абстрактная Фабрика от Фабричного Метода.|Design|[Factory Method](https://github.com/1slash77/lnand2/wiki/Design-Patterns#factory-method)<br>[Abstract Factory](https://github.com/1slash77/lnand2/wiki/Design-Patterns#abstract-factory)<br>[Iterator](https://github.com/1slash77/lnand2/wiki/Design-Patterns#iterator)|
|17|Прочитать про SOLID, KISS, DRY и другие принципы разработки.|Design||
|19|Как сравниваются объекты?|Java/Kotlin|[.equals() & .hashCode() & HashMap](https://github.com/1slash77/lnand2/wiki/.equals()-&-.hashCode()-&-HashMap)|
|20|Что такое sealed class?|||
|21||||
|22||||
