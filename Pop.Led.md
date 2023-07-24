Led  

------------------
## Class Led


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Led(dev='can0',bitrate=500000)` : Led object.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`on(led_id)` : Turn on led.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`led_id` : Led number to turn on. range 0 ~ 7.    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`off(led_id)` : Turn off led.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`led_id` : Led number to turn on. range 0 ~ 7.    
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`allOn(led_id)` : Turn on all led.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`allOff(led_id)` : Turn off all led.  
<br/>


* **Example**
~~~python
from pop.Led import Led
import time 

led = Led()

for i in range(8):
    led.on(i)
    time.sleep(1)

for i in range(8):
    led.off(i)
    time.sleep(1)

~~~

