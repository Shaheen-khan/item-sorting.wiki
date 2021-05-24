# Introduction

Sorting is a process of arranging the items systematically. This process is required to be carried out in
various fields of daily life. Nowadays there is consumers demand for quality of the product. Sorting parameters may be size, color, weight etc. Among these, weight is something that we cannot predict or calculate only by visual inspection, unlike other parameters. The proposed system can be effective in the situations where weight of the object is the design metric to sort. In the courier companies, charges are incurred
depending upon the weight of the package, there is need to sort the packages on the basis of weight.


***


## Construction

The proposed model mainly consists of mechanical components like a conveyer belt, DC motors, rollers
coupled with electronic components like load cell, microcontroller, circuit board and display. Out of the two DC
motors, one is used to rotate the input roller and the other actuates the collector bucket. The belt
is mounted over the rollers and the load cell is fitted under the top layer of belt with the help of metallic strips.
Electronic circuit board works together with load cell unit and is mounted on the base to guide both the motors for
rotation. At the end of the conveyor is a cylindrical bucket with three compartments, each representing a certain
range of weight. The Bucket is a rotary component driven by DC motor whose rotation is controlled by the
microcontroller.


***

## Methodology

When an object is placed on the conveyor belt, it is sensed by the load cell which then generates an analog
output. The output voltage of load cell, which is analog, is proportional to the weight of the object. The analog
output is converted into a digital signal by an AD converter, before being sent to the arduino microcontroller. The
arduino then actuates the input DC motor (motor 1) which drives the roller and ultimately the conveyor belt. The
weight measured is displayed on a LCD provided on the base. Based on the weight of the object, the arduino
provides a signal to the stepper motor (motor 2) which results into a rotation by the desired number of steps. This
results into the object being collected in the appropriate section of the collector bucket.


***


## Key Elements

* Conveyor Belt : Conveyor belt is mounted on the rollers. Conveyor belt system carries the objects till the
collector bucket and the object falls in the appropriate section.

![https://github.com/Shaheen-khan/item-sorting/wiki/_new](https://www.shutterstock.com/image-illustration/boxes-on-conveyor-roller-3d-rendering-573099904)

* DC Motors

![https://github.com/Shaheen-khan/item-sorting/wiki/_new](https://www.shutterstock.com/image-vector/dc-motor-colored-black-outline-1102522121)

* Load Cell : Load cell is a mechatronic component which generates an analog output proportional to
weight. Load cell is mounted just below
the conveyor belt with the help of metal strips.

![https://github.com/Shaheen-khan/item-sorting/wiki/_new](https://www.shutterstock.com/image-vector/weighing-load-cell-sensor-1213033663)


* Rollers : Rollers are made of acrylic fiber. The input roller receives the rotation from the DC motor and
drives the conveyor.

* Sensor: A sensor is a device that converts the data (Analog) into data that a computer can understand using ADC (Analog to Digital converter).
An example is hx711 which is commonly used in weighing machines.

![https://github.com/Shaheen-khan/item-sorting/wiki/_new](https://www.google.com/search?q=hx711+module+image&sxsrf=ALeKk02yn9yFIDkAqhRRvSUguwHSZTuzFQ:1621844995047&source=lnms&tbm=isch&sa=X&ved=2ahUKEwiIv7228-HwAhXzzDgGHdTmBuAQ_AUoAXoECAEQAw&biw=1492&bih=730#imgrc=AItvmVQET451mM)

* Indicators: Indicators are used to monitor the system attributes to prescribed value or state condition and acts as an indicator signal, accident signal, fault signal if it is not accordance with system design.



***

