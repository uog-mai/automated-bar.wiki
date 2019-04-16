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
}

```
***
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

```Pca96585``` is a library for the 16 channel I2C servo driver. It incorporates the ```wiringPi``` across ``I2C`` protocol to map a single PWM pin to multiple servos. 

**Example**
***
```c++
#include <wiringPi.h>
#include <wiringPiI2C.h>
#include "pca9685.h"

const unsigned int m_RPI_pwm_pin = 300;

//Setting up the pca9685
const int pca_setup = pca9685Setup(m_pin_base, 0x40, m_freq);

//Setting up the PWM pin
pca9685PWMReset(pca_setup);
pinMode(m_RPI_pwm_pin, PWM_OUTPUT);

//Writing to the pin
pwmWrite(m_pin_base + m_pin_num , m_pwm_on);

```
***

### HX711

```HX711``` is the library for the HX711 sensor that is used to measure the weight of the fluid being dispensed. 

**Example**
***
```c++
#include <HX711.h>

HX711 scale; // Default constructor was modified to correct pins
const float reading = scale.read_trimmed_avg(); // read weight

```
***

## Acknowledgements

A full list of all the acknowledgements can be found in the following:

* [HX711](https://github.com/aguegu/ardulibs/tree/master/hx711)
* [Pca9685](https://github.com/Reinbert/pca9685)
* [wiringPi](http://wiringpi.com/)
