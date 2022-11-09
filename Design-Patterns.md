### Table of Contents
**[Factory Method](#factory-method)**<br>
**[Abstract Factory](#abstract-factory)**<br>


***

## Factory Method
Factory Method is a creational design pattern that provides an interface for creating objects in a superclass, but allows subclasses to alter the type of objects that will be created.
  
Фабричный метод позволяет создавать объект с базовым интерфейсом, а дочерние классы могут изменить тип создаваемого объекта.

```kotlin
interface Transport {
    fun getName(): String
}

class RoadTransport(): Transport {
    override fun getName() = "road"
}

class SeaTransport(): Transport {
    override fun getName() = "sea"
}

class DeliveryFactory() {
    fun getTransport(): Transport {
        return when(Random.nextInt(1,10)) {
            in(1..4) -> RoadTransport()
            else -> SeaTransport()
        }
    }
}

```



## Abstract Factory
Abstract Factory is a creational design pattern that lets you produce families of related objects without specifying their concrete classes.
  
Абстрактная фабрика — это порождающий паттерн проектирования, который позволяет создавать семейства связанных объектов, не привязываясь к конкретным классам создаваемых объектов.
