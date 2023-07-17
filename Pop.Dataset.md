Pop.Dataset is an easy and fast training library for robot control.  


------------------
## Function Collector


* **Method**

&nbsp;&nbsp;&nbsp;&nbsp;`Collector(name=None)` : Display widget for collecting data.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`name` : Type of data that be collected.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`show()` :   

* **Example**
~~~python
from pop.Dataset import Collector

~~~

------------------
## Class joystick


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`joystick(callback=None)` : Joystick Object  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`callback` :   
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`show()` : Display joystick.  
<br/>

* **Example**
~~~python
from pop.Dataset import joystick

~~~

------------------
## Function Image_Collector


* **Method**

&nbsp;&nbsp;&nbsp;&nbsp;`Image_Collector(separator, camera=None, auto_ready=True, save_per_sec=5)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`separator` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`camera` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`auto_ready` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`save_per_sec` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save_snapshot(directory)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`directory` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save_free()` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save_blocked()` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`control_as_joystick(value)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`value` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`save_as_joystick(value)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`value` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`ready()` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`show()` :   


* **Example**
~~~python
from pop.Dataset import Image_Collector

~~~
