The python bindings allow to easily change the lights of the keyboard by using other programs signals (Email, Weather, etc..). For concrete examples of the bindings take a look to the [examples](https://github.com/rsm-gh/alienware-kbl/wiki/Python-Binding-Examples).

```python
class AlienwareKBL():
		
	def reload_address(self):
	    """
	        Try to make a connection with the Daemon.
	        Returns True or False
	    """
	
	def ping(self):
	    """
	        Check if the Daemon is connected.
	        Returns True or False
	    """ 
	
	def get_address(self):
	    """
	        Return the current URI of the Daemon.
	    """
	
	def get_profile_names(self):
	    """
	        Return a list of the existing profile names.
	    """
	    
	def set_profile(self, profile):
	    """
	        Set a profile from the existing profiles.
	        
	        + 'profile' is the profile name
	    """
	    
	def switch_lights(self):
	    """
	        If the lights are on, put them off
	        or if the lights are off put them on
	    """
	
	def set_lights(self, state):
	    """
	        Turn the lights on or off.
	        
	        + 'state' can be a boolean or a string
	    """
	    
	def set_colors(self, mode, speed, colors1, colors2=None):
	    """
	        Change the colors and the mode of the keyboard.
	        
	        + The available modes are: 'fixed', 'morph', 'blink'
	            'fixed' and 'blink' only takes colors1
	            
	        + Speed must be an integer. 1 =&lt; speed =&lt; 256
	        
	        + colors1 and colors2 can be a single hex color or a list.
	          If both arguments are used, both arguments must have
	          the same number of items.
	    """
```