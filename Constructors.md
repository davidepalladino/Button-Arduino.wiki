**Button** is a library, but in the specifict is a class where you can create objects. The phisical button is a object, where you assign a digital pin for reading the status, if is pressed or not. In this case, you can decide to assign a specific time within which the pressure will be considerated short; after this time will be considerated long. You can create and initialize the object with this different constructors. 
You can see the file header `Button.h` for more details.

### Setting only the pin
This constructor assigns the digital pin to the Button. In example:
```c++
Button button1(4);
```
The only parameter is `uint8_t` type. By default, the long press will be disabled. Here the complete signature:
```c++
Button(uint8_t pin);
```

### Adding the long press
This constructor adds the time for long press. In example:
```c++
Button button1(4, 10000);
```
The second parameter is `uint32_t` type. It is evaluated in milliseconds and will have to be greater than `0` to enable the long press; `0` value, indeed, will disable the functionality. Here the complete signature:
```c++
Button(uint8_t pin, uint32_t timeLongPress);
```

## Use the internal resistor
If you want to use the internal resistor, you must specify `B_PULLUP` as second parameter. Therefore, the variants to specify the type of resistor are:
```c++
Button(uint8_t pin, input_t mode);
```
```c++
Button(uint8_t pin, input_t mode, uint32_t timeLongPress);
```
where `mode` is between `B_PULLUP` and `B_NOPULLUP`. If you specify `B_PULLUP`, the `pinMode` will be set to `INPUT_PULLUP`.