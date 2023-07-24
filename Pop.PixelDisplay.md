PixelDisplay  

------------------
## Class PixelDisplay  


* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`PixelDisplay(dev='can0',bitrate=500000)` : PixelDisplay object.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`dev` : Can device. Default 'can0'.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`bitrate` : Can speed. Default '500000'.  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`HEXtoRGB(color)` : Convert HEX value to RGB array and return.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setColor(x,y,color)` : Color output at x,y coordinates.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`fill(color)` : Output color to all coordinates.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`clear()` : Clear output to all coordinates.  
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setCharecter(char_ascii,color)` : Display ASCII character in color on PixelDisplay.  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`char_ascii` : ASCII characters to print.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`color` : Color to print.  
<br/>

* **Example**
~~~python
from pop.PixelDisplay import PixelDisplay  
import time

pixel = PixelDisplay()

pixel.fill([255,0,0])
time.sleep(1)
pixel.fill([0,255,0])
time.sleep(1)
pixel.fill([0,0,255])
time.sleep(1)
pixel.clear()
~~~

