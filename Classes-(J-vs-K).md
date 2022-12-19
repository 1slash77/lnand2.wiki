# Java
Java has 4 types of nested classes:
- a **static nested** class;
- an **inner** class;
- a **local** class;
- an **anonymous** class;

```java
class Outer {
// A static nested class
    static class ClassStaticNested {
        static void fun1(ClassInner2 ci2) {
        }
    }

// An inner class
    class ClassInner {
        void foo() {
//A local class
            class ClassLocal {
            }
            ClassLocal link = new ClassLocal();

// An anonymous class that overrides "method()" from a base class (ClassInner2)
            ClassStaticNested.fun1(new ClassInner2() {
                int method() {
                    return 0;
                }
            });
        }
    }
```  
  

<details>
<summary>Java nested classes (static and nostatic){...}</summary>

```java
class Outer {
    int aOuter = 1;
    static int aOuterStatic = 2;

    Inner1 inner1 = new Inner1(1003); // An instance of Inner1 class inside an Outer class

    void foo() {
        Inner1.aInner1Static = 44; // Access a static field from an inner class
        StaticInner.aStaticInnerStatic = 66; // Access a static field from an inner static class
    }

    class Inner1 {
        int aInner1 = 3;
        static int aInner1Static = 4;

        Inner1() {
            aInner1 = 3;
        }

        Inner1(int value) {
            aInner1 = value;
        }

        void foo(int value) {
            aOuter = value; // Access outer field
            aOuterStatic = 22; // Access outer static field
            StaticInner.aStaticInnerStatic = 55; // Access static field from other inner class
        }
    }

    static class StaticInner {
        int aStaticInner = 5;
        static int aStaticInnerStatic = 6;

        void foo() {
            //aOuter = 11; //ERROR. Can't access non-static field from a static class
            aOuterStatic = 22;
            StaticInner.aStaticInnerStatic = 55;
        }
    }
}

public class StaticClassSample {
    public static void main() {
        Outer.aOuterStatic = 222;
        Outer.StaticInner.aStaticInnerStatic = 555;
        Outer.Inner1.aInner1Static = 444;

        //Outer.Inner1 oi = new Outer.Inner1(); // ERROR. Can't create an instance ('classes.p1.Outer' is not an enclosing class)

        Outer o1 = new Outer(); // An instance of Outer class with an Inner1 instance inside
        Outer.Inner1 oi1 = o1.new Inner1(3333); // Another instance of Inner1 linked to the Outer instance
        o1.inner1.foo(1000); // Change a field in an instance of Outer class
        oi1.foo(1001); // Change a field in the same instance of Outer class


        Outer.StaticInner osi = new Outer.StaticInner(); // Can create an instance of an inner static class
        //Outer.StaticInner osi1 = o1.new StaticInner(); // ERROR. Can't create
    }
}


```
</details>

<details>
<summary>Java anonymous class{...}</summary>

```java

public class Outer {

    Outer() {
    }

    void method() {
        System.out.println("method экземпляра класса Outer");
    }

    public static void main(String[] args) {
        Outer outter = new Outer() {// в этом месте создается анонимный класс
            {// статический блок инициализации анонимного класса
                super.method(); // вызов метода класса Outer

                method(); // здесь мы можем вызвать method() анонимного класса
                // здесь мы можем вызвать метод nmethod() анонимного класса
                nmethod();
            }

            @Override
            void method() { // переопределение метода в анонимном классе
                System.out.println("method экземпляра анонимного класса ");
            }

            void nmethod() {
                //новый метод который мы добавили
                System.out.println("nmethod экземпляра анонимного класса ");
            }
        }; // здесь заканчивается анонимный класс

        // далее мы можем обратиться только к методу outter.method();
        outter.method();
        // из этого места мы не можем обратиться к методу nmethod()
        //  потому как в Outer этого метода нет и у нас не ссылки на анонимный класс
        //  можете раскоментировать строку ниже чтобы проверить
        // outter.nmethod();
    }
}
  
  
  
// Получить имя анонимного класса
public class Outer1 {
    
    public static void main(String[] args) {
         Runnable anonym = () -> {
            };
         
            String str = anonym.getClass().toString();
            System.out.println(str); 
    }
	  /*  раскомментировать если не поддерживается лямбда
            public static void main(String[] args) 
            {
              Runnable anonym = new Runnable() {
               public void run() {
                                }
                };
              */
}
  
  
  
// Вызов метода анонимного класса
public class Outer2 {
    Outer2(){}
    
    public static void main(String[] args) {
       Runnable outerPlusMethod;
        
        outerPlusMethod = () -> {
            System.out.println("Hello from anonymous");
       };
        
     outerPlusMethod.run(); // вызов добавленного нами метода локального анонимного класса
        
    }
    
}


```

</details>
  
<br>
  
# Kotlin
## Nested, inner classes, companion object  
- a **nested** class can NOT access an outer class's fields;
- an **inner** class can access an outer class's fields;
- a **companion object** instead of a static class (Java)
  
```kotlin
class Outer {
    var vOuter = 1
    val nested = Nested()

    fun foo1() {

    }

    class Nested(var vNested:Int = 2) {
        fun fun1() {
            Outer.vCO = 4; // Can access a companion object
            //this@Outer.vOuter = 11 // ERROR. Can't access Outer class's fields
        }
    }

    inner class Inner {
        var vInner = vOuter // Can access Outer properties
    }

    companion object CO {
        var vCO = 3
    }
}

```

## Data class
It is not unusual to create classes whose main purpose is to hold data. In such classes, some standard functionality and some utility functions are often mechanically derivable from the data. In Kotlin, these are called data classes and are marked with data:

`data class User(val name: String, val age: Int)`

The compiler automatically derives the following members from all properties declared in the primary constructor:
  
- `equals()`/`hashCode()` pair

- `toString()` of the form "User(name=John, age=42)"
  
- [`componentN()` functions](https://kotlinlang.org/docs/destructuring-declarations.html) corresponding to the properties in their order of declaration.
  
- `copy()` function (see below).

To ensure consistency and meaningful behavior of the generated code, data classes have to fulfill the following requirements:

- The primary constructor needs to have at least one parameter.

- All primary constructor parameters need to be marked as val or var.

- Data classes cannot be abstract, open, sealed, or inner.