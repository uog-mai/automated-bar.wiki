## Server

### Python3

In order to install and run the modules ```Flask``` and ```Pybind11``` users need to install ```Python3``` and subsequently ```pip3``` the ```Python3``` package manager.

### Flask

``Flask`` is a micro-framework web server that provides the the underlying functionality that allows setting up web-hooks with ease. It provides wrapper functions for certain user defined URL extensions so that custom commands can triggered.

**Example**
***
```python
from flask import Flask

@app.route('/get_drink', methods=['POST'])
def get_drink():
     #implement drink retrieval
```
***


### Pybind11

```Pybind11``` is a python/C++ binding module that is used to compile the c++ to a shared object (.so) as opposed to an executable. This allows the the python web server to access object methods in the shared object and call them during run time.

**Example**
***
```c++
bool dispense_drink(){
//Some functionality
}

PYBIND11_MODULE(libextension, m) 
{
    m.def("dispense_drink", &dispense_drink, "A function which serves a desired drink");
    m.def("replace_drink", &replace_drink, "A function which replaces a drink at a certain position with a new one");
}

```

```python

import libextension

libextension.dispense_drink("Rum", 30)

```
***

## Firmware

### wiringPi

```wiringPi``` is a c/c++ library that allows users to interface with the GPIO pins on the Raspberry Pi. It abstracts away  manipulating and reading register values through functions wit similar syntax to that of arduino.

**Example**
***
```c++
#include <wiringPi.h>

const int target_pin = 10;
pinMode(target_pin, INPUT)
const int reading = digitalRead(target_pin)

```
***

### Pca9685 

### HX711

### QT
