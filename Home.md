**Using GitHub**     
All class info, code, and instructions will be posted in this GitHub repository.     
The main "[Bleep Wiki](https://github.com/BleepLabs/Bleep-wiki/wiki)" contains lots of miscellaneous info on coding, synthesis, LEDs, and more. 
The code examples for the class can be accessed by clicking `<> Code` in the top left.  
Zoom recordings will be sent to you via email as this page is public.  
    
**High tech code sharing system: [Paste is the Place](https://docs.google.com/document/d/1oBrYN54ojTY1UlSxNmihalkF6s6r3IirpRY0Y-UbBBY/edit)**   
You can also use [Pastebin](https://pastebin.com/) and send me a link. No need to make an account.  
   
**Tentative class schedule:**   
  
### Class #1  
What is Arduino?      
Hardware basics   
Arduino syntax and functions. [Arduino reference](https://www.arduino.cc/reference/en/).        
Code basics   
"Homework" [Install Arduino](https://github.com/BleepLabs/dadageek-April-21/wiki/Arduino-software-first-steps)     
[Commented code](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Arduino-Synthesis-Oct-21/tree/main/Class_code/Class_1)   
      
### 2  
[Commented Code](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Arduino-Synthesis-Oct-21/tree/main/Class_code/Class_2)     
Required libraries: [Bounce2](https://github.com/thomasfredericks/Bounce2/archive/refs/heads/master.zip), [WS2812 Serial](https://github.com/PaulStoffregen/WS2812Serial/archive/refs/heads/master.zip)  
Using the Bleep Base hardware    
LEDs    
Your first code       
[Cheat sheet / review](https://github.com/BleepLabs/Arduino-Synthesis-Oct-21/wiki/Class-2-cheat-sheet)  
   
Prompts:  
* Add more "button modes"  
* Use pots to control the color of the lights separately  
* Add and LFO to change an LED's variable  
       
      
   
    
### 3   
[Code](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Arduino-Synthesis-Oct-21/tree/main/Class_code/Class_3)     
The Audio library - [Notes](https://github.com/BleepLabs/dadageek-April-21/wiki/The-Teensy-Audio-library)    
Synth basics - [Notes](https://github.com/BleepLabs/dadageek-April-21/wiki/Synthesis-basics)       
  
### 4  
[Code](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Arduino-Synthesis-Oct-21/tree/main/Class_code/Class_4)     
Making music with arrays     
More audio library functions     
         
Prompts:  
* More sequencer sounds  
* Add another mode to the sequencer that uses the same sounds but changes what arrays they are using  
* More fx in series or parallel   

[Sublime text](https://www.sublimetext.com/3)  
[vscode](https://learn.sparkfun.com/tutorials/efficient-arduino-programming-with-arduino-cli-and-visual-studio-code/all)  

       
### 5   
[Code](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Arduino-Synthesis-Oct-21/tree/main/Class_code/Class_5)     
Audio input    
Making noise   
  
### 6  
[Code](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Arduino-Synthesis-Oct-21/tree/main/Class_code/Class_6)       
Using the photocell   
Pots as switches   
Arpeggiators    
Tuning and scales   
More effects    
   One thing I forgot to mention about filters in series. If they are the same type with the same settings, like 3 low passes in a row, the drop off, aka poles, of the output will be more abrupt and the resonance will be louder.  
    
### 7  
MIDI  
Download libraries: [bleep_base_2v1](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Arduino-Synthesis-Oct-21/tree/main/libraries/bleep_base_2v1) and [bleep_audio](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Arduino-Synthesis-Oct-21/tree/main/libraries/bleep_audio)   
[Code](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Arduino-Synthesis-Oct-21/tree/main/Class_code/Class_7)       

   
       
### 8   
[Code](https://downgit.github.io/#/home?url=https://github.com/BleepLabs/Arduino-Synthesis-Oct-21/tree/main/Class_code/Class_8)       
[Switch case](https://www.arduino.cc/reference/en/language/structure/control-structure/switchcase/)  
Here's the example I gave for `while` and its corresponding `for` statement.

  `for (int i = 0; i < 8; i = i + 1)  {`  
    `//the stuff`  
    `}`  
    
  Is the same as:    
    
  `int i=0;`  
  `while(i<8){`  
    `//the stuff`  
    `i++;`   
  `}`  
  
There is also [do while](https://www.arduino.cc/reference/en/language/structure/control-structure/dowhile/)  

  
    
### Online Exhibition   
[Nov 20th](https://www.eventbrite.com/e/dadageek-exhibition-fall-2021-austin-studio-tour-event-tickets-198361734287?aff=odeimcmailchimp&mc_cid=49a3d2a270&mc_eid=b27720dca6)    

