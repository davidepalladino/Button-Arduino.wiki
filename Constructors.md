Button is a library, but in the specifict is a class where you can create objects. The phisical button is a object, where you assign a digital pin for read the status, if is `HIGH` or `LOW`. If you want, you can enable to execute a specific operation when the pressure is short or long. In this case, you can decide to assign a specific time within which the pressure will be considerated short; after this time will be considerated long. You can create and initialize the object with three different constructors.

## First constructor
The first constructor assign the digital pin to the Button. In example:
```c++
Button button1(4);
```
The only parameter is `unsigned short` type. Automatically, the `pinMode` will be set to `INPUT_PULLUP`. By default, the time for the long press will be 5000 millisencods, defined in `DEFAULT_LONG_PRESSURE`, and the pointers will be assigned to `NULL`.

## Second constructor
The second constructor add the time for long press. In example:
```c++
Button button1(4, 10000);
```
The second parameter is `unsigned long` type. Also here, the pointers will be assigned to `NULL`.

## Third constructor
The third and last constructors add the two pointer to the procedures for the short and long press, respectively. In example:
```c++
Button button1(4, 10000, shortProcedure, longProcedure);
```
The third and fourth parameters are procedures without parameters, because their type is `ptrProcedure`. if you want, you can canhe this modifying the file header `Button.h` and the implementation `Button.cpp`.

## Summary
Finally, here the signatures of the three constructors:
```c++
Button(unsigned short pinButton);
```
```c++
Button(unsigned short pinButton, unsigned long timeLongPress);
```
```c++
Button(unsigned short pinButton, unsigned long timeLongPress, ptrProcedure ptrActionShort, ptrProcedure ptrActionLong);
```
You can see the file header `Button.h` for more details.
