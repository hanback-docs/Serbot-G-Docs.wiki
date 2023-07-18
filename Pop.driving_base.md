Pop.driving_base  

------------------
## Class DrivingBase


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`DrivingBase(dev='can0',bitrate=500000)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`transfer()` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`move(angle, speed=None)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`angle` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`rotate(speed=None)` :    

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`speed` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`stop()` :   
<br/>

* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`speed` :   
<br/>

* **Example**
~~~python
from pop.driving_base import DrivingBase

~~~