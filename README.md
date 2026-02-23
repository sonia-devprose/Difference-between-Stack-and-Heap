# Difference-between-Stack-and-Heap
| **Stack (stores value or reference)**                                                 | **Heap (stores actual objects/data)**                          |
| ------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| **Local primitive variable**<br>`int x = 5;`                                          | **Object created with `new`**<br>`Car c = new Car("Red");`     |
| **Method parameter**<br>`void drive(int speed) {}`                                    | **Instance variable (field)**<br>`class Car { String color; }` |
| **Object reference variable**<br>`Car c;`                                             | **Primitive instance field**<br>`class Car { int year; }`      |
| **Reference assigned to object**<br>`Car c = new Car("Red");` *(reference part only)* | **Array object**<br>`int[] arr = new int[5];`                  |
| **Local reference set to null**<br>`c = null;`                                        | **String object**<br>`String s = "Hello";`                     |
| **Wrapper reference variable**<br>`Integer num;`                                      | **Wrapper object**<br>`Integer num = new Integer(10);`         |
| **Method call frame**<br>`main()`                                                     | **Multiple objects**<br>`new Car("Red"); new Car("Blue");`     |

