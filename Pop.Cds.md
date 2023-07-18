Cds  

------------------
## Class Cds


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Cds(dev='can0',bitrate=500000)` : Cds object.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` :   
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`read()` : return cds adc value  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`callback(func,repeat=1,param=None)` : set callback  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`func` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`repeat` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`param` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`stop()` : stop callback and can broadcast.  
<br/>

* **Example**
~~~python
from pop.Cds import Cds

~~~

