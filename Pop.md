-----------
## Class Camera
> Camera class

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Camera(width=224, height=224, cap_mode=0)` : Camera object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`width` : camera width. default 224  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`height` : camera height. default 224  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cap_mode` : default 0  
<br/>

* **Variables**
   
&nbsp;&nbsp;&nbsp;&nbsp;`value` : Return real-time camera image    
<br/>

* **Methods**
   
&nbsp;&nbsp;&nbsp;&nbsp;`show()` : display camera image  
<br/>

* **Example**
~~~python
from pop import Camera

~~~

-----------
## Class IPyCamera
> Camera class used in Jupyter-Lab

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`IPyCamera(width=224, height=224, cap_mode=0, auto_load=True)` : IPyCamera object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`width` : camera width. default 224  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`height` : camera height. default 224  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cap_mode` : default 0  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`auto_load` : True
<br/><br/>


* **Variables**

&nbsp;&nbsp;&nbsp;&nbsp;`value` : Return real-time camera image  
<br/>

* **Methods**

&nbsp;&nbsp;&nbsp;&nbsp;`show()` : display camera image  
&nbsp;&nbsp;&nbsp;&nbsp;`stop()` : stop display camera image  
<br/>

* **Example**
~~~python
# in Jupyter-lab
from pop import IPyCamera
cam = IPyCamera(300,300)
cam.show()
~~~

-----------
## Class Audio
> Audio

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Audio(blocking=True, cont=False)` : Audio object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`blocking` : default True  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cont` : default False  
<br/>

* **Methods**
   
&nbsp;&nbsp;&nbsp;&nbsp;`stop()` :   
&nbsp;&nbsp;&nbsp;&nbsp;`close()` :   
<br/>

* **Example**
~~~python
from pop import Audio

~~~

-----------
## Function audio_play
> audio_play

* **Method**

&nbsp;&nbsp;&nbsp;&nbsp;`audio_play(file)` : audio_play  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`file` :   
<br/>

* **Example**
~~~python
from pop import audio_play

~~~

-----------
## Class AudioPlay
> AudioPlay. Inherited Audio class.

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`AudioPlay(file, blocking=True, cont=False)` : AudioPlay object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`file` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`blocking` : default True  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cont` : default False  
<br/>

* **Methods**
   
&nbsp;&nbsp;&nbsp;&nbsp;`run()` :   
&nbsp;&nbsp;&nbsp;&nbsp;`isPlay()` :   
<br/>

* **Example**
~~~python
from pop import AudioPlay

~~~

-----------
## Class AudioPlayList
> AudioPlayList. Inherited Audio class.

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`AudioPlayList(files, blocking=True, cont=False)` : AudioPlayList object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`files` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`blocking` : default True  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cont` : default False  
<br/>

* **Methods**
   
&nbsp;&nbsp;&nbsp;&nbsp;`run()` :   
&nbsp;&nbsp;&nbsp;&nbsp;`isPlay()` :   
<br/>

* **Example**
~~~python
from pop import AudioPlayList

~~~

-----------
## Class AudioRecord
> AudioRecord. Inherited Audio class.

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`AudioRecord(file, sFormat=8, sChannel=1, sRate=48000, sFramePerBuffer=1024)` : AudioRecord object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`file` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sFormat` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sChannel` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sRate` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sFramePerBuffer` :   
<br/>

* **Methods**
   
&nbsp;&nbsp;&nbsp;&nbsp;`run()` :   
<br/>

* **Example**
~~~python
from pop import AudioRecord

~~~

-----------
## Class Tone
> Tone. 

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`Tone(tempo=100, volume=.5, rate=48000, channels=1)` : Tone object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`tempo` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`volume` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`rate` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`channels` :   
<br/>

* **Methods**
   
&nbsp;&nbsp;&nbsp;&nbsp;`close()` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setTempo(tempo)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`tempo` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`rest(duration)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`duration` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`play(octave, pitch, duration)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`octave` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pitch` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`duration` :   
<br/>

* **Example**
~~~python
from pop import Tone

~~~

-----------
## Class SoundMeter
> SoundMeter. 

* **Initialization**

&nbsp;&nbsp;&nbsp;&nbsp;`SoundMeter(sampleFormat=pyaudio.paInt16, channelNums=1, framesPerBuffer=1024, sampleRate=48000)` : SoundMeter object

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sampleFormat` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`channelNums` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`framesPerBuffer` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sampleRate` :   
<br/>

* **Methods**
   
&nbsp;&nbsp;&nbsp;&nbsp;`stop()` :   
<br/>

&nbsp;&nbsp;&nbsp;&nbsp;`setCallback(func, *args)` :   

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Params**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`func` :   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`*args` :   
<br/>

* **Example**
~~~python
from pop import Tone

~~~