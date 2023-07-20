Pir  

------------------
## Class Pir


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Pir(dev='can0',bitrate=500000)` : Pir object.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`read(scale,pitch,duration=0)` : Return pir sensor value. 0 means non detect. 1 means detect.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`scale` : Octaves, expressed in increments of 1 to 8. The commonly expressed degree is a 4-octave degree.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pitch` : The musical scale, ‘Do Re Mi Fa So La Si’ is expressed in numbers and expressed as numbers from 1 to 12, and the scale including # is also output. For example, if you want to express '#do', enter 2, and 8 for 'sol'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`duration` : Duration for output.  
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
from pop.Pir import Pir  

~~~

