After the creation of the object, you'll be able to change the time for long pressure, or the pointers of the procedures. Above all, you can read the status of the button, if is short or not. Here the public methods, but you can see the file header `Button.h` for more details.

### setTimeLongPress
With this method you can set the time in milliseconds for the long press. Moreover, it will have to be greater than `0` to enable it; this value, indeed, will disable the functionality. In example:
```c++
button1.setTimeLongPress(3000);
```
The only parameter is `uint32_t` type, and there is not a return value. Here the complete signature:
```c++
void setTimeLongPress(uint32_t timeLongPress);
```

### setPtrActionShort and setPtrActionLong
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

### getTimeLongPress
With this method you can get the actual time in milliseconds for the long press. In example:
```c++
unsigned long whatLong = button1.getTimeLongPress();
```
There is not parameters, and the return value is `uint32_t` type. Here the complete signature:
```c++
uint32_t getTimeLongPress();
```

### checkPress
With this method you can get the actual press, both for short and long. If the pressure is continuous, you will not remain in the method. In example:
```c++
int8_t whatIs = button1.checkPress();
```
There is not parameters, and the return value is `int8_t` type. Most important, the values are:
* `-1` for long press, if is set;
*  `0` for none press;
*  `1` for short press.

Here the complete signature:
```c++
int8_t checkPress();
```