Classes that can obtain Dust(Optional) information of AIoT SerBot G

------------------
## Class Dust


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Dust(dev='can0',bitrate=500000)` : Dust object.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`read()` : return Dust value. pm_1p0, pm_2p5, pm_10  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`callback(func,repeat=1,param=None)` : set callback  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`func` : Function to use when calling Callback.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`repeat` : Can broadcast interval.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`param` : Parameters passed to the Callback function , Default None.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`stop()` : stop callback and can broadcast.  
<br/>

* **Example**
~~~python
from pop.Dust import Dust
dust = Dust()
print(dust.read())

~~~

