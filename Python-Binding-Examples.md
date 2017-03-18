**Index:**
* [Testing all the methods](https://github.com/rsm-gh/alienware-kbl/wiki/Python-Binding-Examples#testing-all-the-bindings)
* [Changing the lights by following the CPU Temperature](https://github.com/rsm-gh/alienware-kbl/wiki/Python-Binding-Examples#changing-the-lights-by-following-the-cpu-temperature)
* [Changing the lights by following the weather](https://github.com/rsm-gh/alienware-kbl/wiki/Python-Binding-Examples#changing-the-lights-by-following-the-weather)

***


## Testing all the bindings

```python
#!/usr/bin/python3
#

import time
from AlienwareKBL import AlienwareKBL 
 
AKBLConnection=AlienwareKBL()
 
lights_test=True
profiles_test=True
colors_test=True
speed_test=True
colors_multiple_test=True


if not AKBLConnection.ping():
	print("The conection with the daemon is off")
	
else:
  
 """
     Each command is called as:
     
         print( &lt;command_name&gt;, &lt;command&gt; )
         
     To check if the commands succeed. You don't 
     really need to do this in your code!
 """

 if lights_test:
     print('lights off', AKBLConnection.set_lights(False))
     time.sleep(2)
     print('lights on', AKBLConnection.set_lights(True))
     time.sleep(2)
     print('switch lights', AKBLConnection.switch_lights())


 if profiles_test:
     for profile_name in AKBLConnection.get_profile_names():
         print('set profile:', profile_name, AKBLConnection.set_profile(profile_name))
         time.sleep(5)


 color1='#F7F200'
 color2='#0018FF'

 if colors_test:
     print('set_colors blink', AKBLConnection.set_colors('blink', 100, color2))
     time.sleep(5)
     print('set_colors fixed', AKBLConnection.set_colors('fixed', 100, color1))
     time.sleep(5)
     print('set_colors morph', AKBLConnection.set_colors('morph', 100, color1, color2))

      
 if speed_test:
     print('set_colors blink', AKBLConnection.set_colors('blink', 1, color2))
     time.sleep(5)
     print('set_colors blink', AKBLConnection.set_colors('blink', 100, color2))
     time.sleep(5)
     print('set_colors blink', AKBLConnection.set_colors('blink', 256, color2))
     time.sleep(5)

  
 if colors_multiple_test:
     colors1='#0600FF' 
     colors2='#FF00E5'
      
     print('set_colors multiple blink', AKBLConnection.set_colors('blink', 100, colors2))
     time.sleep(5)
     print('set_colors multiple morph', AKBLConnection.set_colors('morph', 100, colors1, colors2))
     time.sleep(5)
     print('set_colors mutlple fixed', AKBLConnection.set_colors('fixed', 100, colors1))
```

## Changing the lights by following the CPU Temperature

```python
#!/usr/bin/python3
#

import os
import time 
from AlienwareKBL import AlienwareKBL   

def get_max_temp():
    """
        Get the maximum temperature of the CPU by 
        using the bash commands "sensors"
    """
    output=os.popen('''sensors''')
    lines= output.readlines()
    
    max_temperature=0
    
    for line in lines:
        if '°C' in line:
            temp = line.split('+')[1]
            temp = temp.split('°')[0]
            temp = float(temp)
            
            if temp &gt; max_temperature:
                max_temperature=temp
            
    return max_temperature      


if __name__ == '__main__':

    akbl=AlienwareKBL()

    if not akbl.ping():
        print("The alienware-kbl daemon is off.")
    else:
        while True:
            
            max_temperature=get_max_temp()
            print("The maximum temperature is", max_temperature)
            
            if max_temperature &lt;= 0:
                akbl.set_colors('fixed', 100, '#000000') # black
            elif max_temperature &lt;= 20:
                akbl.set_colors('fixed', 100, '#02EDFF') # cyan
            elif max_temperature &lt;= 55:
                akbl.set_colors('fixed', 100, '#0000FF') # blue
            elif max_temperature &lt;= 70:
                akbl.set_colors('fixed', 100, '#FFE900') # yellow
            elif max_temperature &lt;= 85:
                akbl.set_colors('fixed', 100, '#FF7800') # orange
            elif max_temperature &lt;= 95:
                akbl.set_colors('fixed', 100, '#FF0014') # red
            else:
                akbl.set_colors('blink', 100, '#FF0014') # red

            time.sleep(5) # seconds
		</code></pre>
		<p>Note that if you want to test the code, you can just create a fake temperature:</p>
		<pre class="CHpython"><code>
    else:
        max_temperature=0
        while True:
            #max_temperature=get_max_temp()
                    .
                    .
                    .
            max_temperature+=10
            time.sleep(5)
```
## Changing the lights by following the weather

```python
#!/usr/bin/python3
#

import os
import time 
from AlienwareKBL import AlienwareKBL   

def get_max_temp():
    """
        Get weather temperature and make a linear
        scale: 40°C &lt;==&gt; 100
        
        (The linear scale is only to adapt this function
         to the previous script)
    """
    
    # get the temperature
    output=os.popen('''inxi -w''')
    line=output.read()      
    try:
        temp_str=line.split(' C')[0].split('(')[1]
        max_temperature=float(temp_str)
    except Exception as e:
        print(e)
        max_temperature=0
        
    # adapt it
    max_temperature=(max_temperature*10)/4

    return max_temperature    


if __name__ == '__main__':

    akbl=AlienwareKBL()

    if not akbl.ping():
        print("The alienware-kbl daemon is off.")
    else:
        while True:
            
            max_temperature=get_max_temp()
            print("The maximum temperature is", max_temperature)
            
            if max_temperature &lt;= 0:
                akbl.set_colors('fixed', 100, '#000000') # black
            elif max_temperature &lt;= 20:
                akbl.set_colors('fixed', 100, '#02EDFF') # cyan
            elif max_temperature &lt;= 55:
                akbl.set_colors('fixed', 100, '#0000FF') # blue
            elif max_temperature &lt;= 70:
                akbl.set_colors('fixed', 100, '#FFE900') # yellow
            elif max_temperature &lt;= 85:
                akbl.set_colors('fixed', 100, '#FF7800') # orange
            elif max_temperature &lt;= 95:
                akbl.set_colors('fixed', 100, '#FF0014') # red
            else:
                akbl.set_colors('blink', 100, '#FF0014') # red

            time.sleep(5) # seconds		
```
