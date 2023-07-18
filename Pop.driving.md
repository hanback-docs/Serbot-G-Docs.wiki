Pop.driving   

------------------
## Class DrivingBase
> Inherited Pop.DrivingBase DrivingBase class.

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`DrivingBase(dev='can0',bitrate=500000)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`forward(speed=None)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`backward(speed=None)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`spin(speed=None)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` :   
<br/>

* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`steering` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`pid` :   
<br/>

* **Functions**

&nbsp;&nbsp;&nbsp;&nbsp;`steering(r)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`r` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`pid(on)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`on` :   
<br/>

* **Example**
~~~python
from pop.driving import Driving

~~~