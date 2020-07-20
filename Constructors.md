`Button` is a library, but in the specifict is a class where you can create objects. The phisical button is a object, where you assign a digital pin for reading the status, if is pressed or not. If you want, you can enable to execute a specific operation when the pressure is short or long. In this case, you can decide to assign a specific time within which the pressure will be considerated short; after this time will be considerated long. You can create and initialize the object with three different constructors. 
You can see the file header `Button.h` for more details.

### First constructor
The first constructor assigns the digital pin to the Button. In example:
```c++
Button button1(4);
```
The only parameter is `uint8_t` type. Automatically, the `pinMode` will be set to `INPUT`. By default, the long press will be disabled, with the `0` value, and the pointers will be assigned to `NULL`. Here the complete signature:
```c++
Button(uint8_t pinButton);
```

### Second constructor
The second constructor adds the time for long press. In example:
```c++
Button button1(4, 10000);
```
The second parameter is `uint32_t` type. It is evaluated in milliseconds and will have to be greater than `0` to enable the long press; `0`value, indeed, will disable the functionality. Also here, the pointers will be assigned to `NULL`. Here the complete signature:
```c++
Button(uint8_t pin, input mode, uint32_t timeLongPress);
```

### Third constructor
The third and last constructors adds the two pointer to the procedures for the short and long press, respectively. In example:
```c++
Button button1(4, 10000, shortProcedure, longProcedure);
```
The third and fourth parameters are procedures without parameters, because their type is `ptrProcedure`. If you want, you can change it in the file header `Button.h` and the implementation `Button.cpp`. Here the complete signature:
```c++
Button(uint8_t pin, uint32_t timeLongPress, ptrProcedure ptrActionShort, ptrProcedure ptrActionLong);
```
## Use the internal resistor
If you want to use the internal resistor, you must specify `PULLUP` (`INTERNAL_RESISTOR` if the board is an ESP family) as second parameter. Therefore, the variants to specify the type of resistor are:
```c++
Button(uint8_t pin, input_t mode);
```
```c++
Button(uint8_t pin, input_t mode, uint32_t timeLongPress);
```
```c++
Button(uint8_t pin, input_t mode, uint32_t timeLongPress, ptrProcedure ptrActionShort, ptrProcedure ptrActionLong);
```
where `mode` is between `PULLUP` and `NO_PULLUP`. If you specify `PULLUP`, the `pinMode` will be set to `INPUT_PULLUP`.
Finally, for the boards of ESP family, the symbolic constant for `PULLUP` is `INTERNAL_RESISTOR`, and `NO_PULLUP` is `EXTERNAL_RESISTOR`