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

AKBLConnection = AlienwareKBL()

lights_test = True
profiles_test = True
colors_test = True
speed_test = True
colors_multiple_test = True


if not AKBLConnection.ping():
    print("The conection with the daemon is off")

else:

    """
        Each command is called as: print(<command_name>, <command>)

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
            print(
                'set profile:',
                profile_name,
                AKBLConnection.set_profile(profile_name))
            time.sleep(5)

    color1 = '#F7F200'
    color2 = '#0018FF'

    if colors_test:
        print(
            'set_colors blink',
            AKBLConnection.set_colors(
                'blink',
                100,
                color2))
        time.sleep(5)
        print(
            'set_colors fixed',
            AKBLConnection.set_colors(
                'fixed',
                100,
                color1))
        time.sleep(5)
        print(
            'set_colors morph',
            AKBLConnection.set_colors(
                'morph',
                100,
                color1,
                color2))

    if speed_test:
        print(
            'set_colors blink',
            AKBLConnection.set_colors(
                'blink',
                1,
                color2))
        time.sleep(5)
        print(
            'set_colors blink',
            AKBLConnection.set_colors(
                'blink',
                100,
                color2))
        time.sleep(5)
        print(
            'set_colors blink',
            AKBLConnection.set_colors(
                'blink',
                256,
                color2))
        time.sleep(5)

    if colors_multiple_test:
        colors1 = '#0600FF'
        colors2 = '#FF00E5'

        print(
            'set_colors multiple blink',
            AKBLConnection.set_colors(
                'blink',
                100,
                colors2))
        time.sleep(5)
        print(
            'set_colors multiple morph',
            AKBLConnection.set_colors(
                'morph',
                100,
                colors1,
                colors2))
        time.sleep(5)
        print(
            'set_colors mutlple fixed',
            AKBLConnection.set_colors(
                'fixed',
                100,
                colors1))

```

## Changing the lights by following the CPU Temperature

To make work the following script the dependence `lm_sensors` must be installed. You can check it by running the command `sensors`:

```bash
[user@hostname ~]$ sensors
coretemp-isa-0000
Adapter: ISA adapter
Package id 0:  +66.0 C  (high = +86.0 C, crit = +100.0 C)
Core 0:        +58.0 C  (high = +86.0 C, crit = +100.0 C)
Core 1:        +56.0 C  (high = +86.0 C, crit = +100.0 C)
Core 2:        +59.0 C  (high = +86.0 C, crit = +100.0 C)
Core 3:        +53.0 C  (high = +86.0 C, crit = +100.0 C)
```

```python
#!/usr/bin/python3
#

import os
import time
from AlienwareKBL import AlienwareKBL


def get_max_temp():
    """
        Return a float of the maximum CPU temperature (°C) 
        by using the bash command "sensors". 
    """
    output = os.popen('''sensors''')
    lines = output.readlines()

    max_temperature = 0

    for line in lines:
        if '°C' in line:
            temp = line.split('+')[1]
            temp = temp.split('°')[0]
            temp = float(temp)

            if temp > max_temperature:
                max_temperature = temp

    return max_temperature

def set_temperature(value):
    """
        Illuminate the computer lights in function of
        the given value.
    """

    print("The temperature is {}°C".format(value))

    if value <= 0:
        akbl.set_colors('fixed', 100, '#000000')  # black
    elif value <= 20:
        akbl.set_colors('fixed', 100, '#02EDFF')  # cyan
    elif value <= 55:
        akbl.set_colors('fixed', 100, '#0000FF')  # blue
    elif value <= 70:
        akbl.set_colors('fixed', 100, '#FFE900')  # yellow
    elif value <= 85:
        akbl.set_colors('fixed', 100, '#FF7800')  # orange
    elif value <= 95:
        akbl.set_colors('fixed', 100, '#FF0014')  # red
    else:
        akbl.set_colors('blink', 100, '#FF0014')  # red


if __name__ == '__main__':

    akbl = AlienwareKBL()

    if not akbl.ping():
        print("The alienware-kbl daemon is off.")
        exit()

    while True:
        temp_val = get_max_temp()
        set_temperature(temp_val)
        time.sleep(5)  # seconds
```
Note that if you want to test the code, you can just create a fake temperature:

```python
if __name__ == '__main__':

    akbl = AlienwareKBL()

    if not akbl.ping():
        print("The alienware-kbl daemon is off.")
        exit()

    temp_val = 0
    while True:
        set_temperature(temp_val)
        temp_val+=10
        time.sleep(5)  # seconds

```
## Changing the lights by following the weather

To make work the following script, the dependence `inxi` must be installed. You can check it by using running the command `inxi -w`.
```bash
[user@hostname ~]$ inxi -w
Weather:   Conditions: 79 F (26 C) - Clear Time: August 22, 10:57 PM CEST
```

```python
#!/usr/bin/python3
#

import os
import time
from AlienwareKBL import AlienwareKBL


def get_max_temp():
    """
        Return a float of local weather temperature (°C)
        by using the bash command `inxi -w`.
    """

    output = os.popen('''inxi -w''')
    line = output.read()
    try:
        temp_str = line.split(' C')[0].split('(')[1]
        max_temperature = float(temp_str)
    except Exception as e:
        print(e)
        max_temperature = 0

    return max_temperature


def set_temperature(value):
    """
        Illuminate the computer lights in function of
        the given value.
    """

    print("The temperature is {}°C".format(value))

    if value <= 0:
        akbl.set_colors('fixed', 100, '#000000')  # black
    elif value <= 5:
        akbl.set_colors('fixed', 100, '#02EDFF')  # cyan
    elif value <= 10:
        akbl.set_colors('fixed', 100, '#0000FF')  # blue
    elif value <= 18:
        akbl.set_colors('fixed', 100, '#FFE900')  # yellow
    elif value <= 25:
        akbl.set_colors('fixed', 100, '#FF7800')  # orange
    elif value <= 30:
        akbl.set_colors('fixed', 100, '#FF0014')  # red
    else:
        akbl.set_colors('blink', 100, '#FF0014')  # red


if __name__ == '__main__':

    akbl = AlienwareKBL()

    if not akbl.ping():
        print("The alienware-kbl daemon is off.")
        exit()

    while True:
        temp_val = get_max_temp()
        set_temperature(temp_val)
        time.sleep(5)  # seconds

```