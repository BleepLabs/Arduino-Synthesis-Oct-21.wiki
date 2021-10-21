### I/O     
`digitalRead(pin)` Read the current state of a pin, returning 0 or 1. Used to simply read the current state of a button    
`analogRead(pin)` Reads the analog voltage of a pin. Used to read the potentiometers. Returns 0-1023, 10 bits.   
‘digitalWrite(pin,level)’ Send 3.3V or 0V to a pin. Used to control a simple LED, like the one attached to pin 13.    
‘analogWrite(pin,level)’ Sends a PWM signal that averages out to be answer between 0-3.3V. Level is 0-255, 8 bits. This can be used for the pin 13 LED as well. Not used for the addressable LEDs.    
     
‘pinMode(pin,mode)` should be used when setting a pin is being written to. `pinMode(13,OUTPUT)`    
When digitally reading a button  `pinMode(pin,INPUT_PULLUP)` is used but this is done in the bleep_base.h so you don’t have to worry about it.   
You don’t have to set a pin as an input for analogRead.    
   
`Serial.print(value)` Send value to the serial monitor.   
`Serial.println(value)` Send value to the serial monitor with a return after it.   
  
`Serial.println(“hello”)` When there are apostrophes around characters it will literally print those characters  
`Serial.println(hello)` Would print a variable named hello    
 You’ll see examples where `Serial.begin(9600)` is called in setup but that is not used with the Teensy. No setup needs to be done for simple printing.   
[Info on serial reading](https://forum.arduino.cc/t/serial-input-basics-updated/382007/3#example-5-receiving-and-parsing-several-pieces-of-data-3) which is way more fiddly.      
  
### Other functions and logic    
`millis()` returns the numer of milliseconds that have elapsed sice the device restarted.   
   
`random(high value)` returns a random integer between 0 and one less that the high value. `random(100)` would give 0-99.     
     
`!` before a variable means opposite, flipping a variable from 0 to 1 or 1 to 0. `mode=!mode` for example.      
       
`map(input, input low, input high, output low, output high` Change the range of a value. Say you want to take the range of a pot and cahnge it from 0-1.0 to 100 to 500. The input variable must be a float. `map(pot, 0, 1.0, 100.0, 500.0)' 
  
`for (initialization; condition; increment){ } ` repeats the code inside its `{ }` as long as the condition is true.    
`for (int i = 0; i < 8; i++)  { }` will repeat the code 8 times, incrementing i by one each time.    
     
`If (statement){ }`    
`else { }`    
If "statement" isn’t true, then execute the code in else’s `{ }`      
  
### Bleep Base functions   
   
`start_bleep_base()` must be called in setup for these functions to work.   
   
`potRead(select)` Read the pots were select is 0-7. Returns 0-1.0 where 0 is fully turned to the left. This function also smooths the pot reading.       
`potReadRaw(select)` returns 0-1.0 but without the smoothing. Use this is the smoothed function is too laggy.     
When you call potRead inside a timing `if` it will be very laggy since it's taking time to make a new reading. For the most part, call `potRead` very quickly.  
     
`pcellRead()` Read the photocell and return 0-1.0 where 0 is dark     
`pcellReadRaw()` Same as above but without smoothing.     
   
Buttons. This uses the bounce2 library.  See this code for an example  
First all the buttons need to be updated using ‘buttons[sel].update()’   
Then you can call one of these functions.    
`if (buttons[sel].fell())` It was not pressed and now it is  
`if (buttons[sel].rose())` It was pressed and now it is not  
`if (buttons[0].read() == 0)` Checks if the button is current pressed or not. 0 is pressed 1 is not pressed    
    
set_LED(LED to change, hue,saturation,value aka brightness)   
LED to change is 0 for the left LED on your board and 1 for the right. YOu can address many more using the output.   
All other values are 0.0 to 1.0   
Hue - 0 is red, then through the ROYGBIV to 1.0 as red again    
Saturation - 0 is fully white, 1 is fully colored.   
Value aka brightness - 0 is off, 1 is the value set by max_brightness.    
   
`LEDs.show()` is called to send the information from `set_LED` to the LEDs   
   
setMaxBrightness(value) Call this in setup to change The highest level brightness can be. By default it’s .25   
   
### Data Types
`int` 16 bit integer. Can hold a value between -32767 and 32768.  If you go over or under the value will wrap around. If you tried to store 32769 in and `int`, that variable would then hold -32767. This is tru for all integer variables. (ok on Teensy it's a 32 bit integer but on every other system is 16 bit. I talk about it as a 16b and we use it as such so when you see other code its less confusing maybe).   
    
`unsigned long` long is 32bits. Unsigned means positive only. This can hold up to 4,294,967,295 which is why we use it to hold the time.  
   
`float` 32 bit floating point number. These variable are actually stores as equations so they take a little longer to do operations on which is why we only use them when decimal precision is necessary.         
To make sure you are outputting a float when you do an operation, add a decimal after a fixed value.     
For example `output = input /12.0`     
Some functions need a floating point input to do the math correctly.    
To turn an integer into a float you can "cast" it. `output = map(float(variable), 0,100,-.5,3.5)` for example.     





