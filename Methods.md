After the creation of the object, you'll be able to change the digital pin, the time for long pressure or the pointers to the procedures. Primarily, you can read the status of the button, if is short or not. Here the public methods, but you can see the file header `Button.h` for more details.

## setPin
With this method you can set the digital pin to the button. Automatically, the `pinMode` will be set to `INPUT_PULLUP`. In example:
```c++
button1.setPin(6);
```
The only parameter is `unsigned short` type, and there is not a return value. Here the complete signature:
```c++
void setPin(unsigned short pin);
```

## setTimeLongPress
With this method you can set the time in milliseconds for the long press. In example:
```c++
button1.setTimeLongPress(3000);
```
The only parameter is `unsigned long` type, and there is not a return value. Here the complete signature:
```c++
void setTimeLongPress(unsigned long timeLongPress);
```

## setPtrActionShort and setPtrActionLong
With this methods you can set the pointer to the procedures. In example:
```c++
button1.setPtrActionShort(executeStart);
```
Similarly is for `setPtrActionShort`, too. The only parameter is `ptrProcedure` type, and there is not a return value. Here the complete signatured:
```c++
void setPtrActionShort(ptrProcedure ptrActionShort);
```
```c++
void setPtrActionLong(ptrProcedure ptrActionLong);
```

## getPin
With this method you can get the actual digital pin. In example:
```c++
unsigned short whatPin = button1.getPin();
```
There is not parameters, and the return value is `unsigned short` type. Here the complete signature:
```c++
unsigned short getPin();
```

## getTimeLongPress
With this method you can get the actual time in milliseconds for the long press. In example:
```c++
unsigned long whatLong = button1.getTimeLongPress();
```
There is not parameters, and the return value is `unsigned long` type. Here the complete signature:
```c++
unsigned long getTimeLongPress();
```

## checkPress
With this method you can get the actual press, both for short and long. If the pressure is continuous, you don't remain in the method. In example:
```c++
unsigned short whatIs = button1.checkPress();
```
There is not parameters, and the return value is `unsigned short` type. Most important, the values are:
* `-1` for long press;
*  `0` for none press;
*  `1` for short press.

Here the complete signature:
```c++
unsigned short checkPress();
```