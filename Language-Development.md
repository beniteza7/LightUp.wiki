# Language development

![alt text](https://github.com/beniteza/LightUp/blob/master/WhatsApp%20Image%202018-05-29%20at%207.51.06%20PM.jpeg?raw=true "Translator_Architecture")

## Module Interactions:

Inside LightUp.py the lexer and parser are located. In this module the file is passed through the lexer to see if there are any errors. It's then sent to the parser which checks if there is already a file that has been previously translated and deletes it if there is. Afterwards, it calls the module CodeGenerator.py to translate the original file, create an “ino” file with the translated code, and upload the translated code to the Arduino. 

## Software Development Environment:

PyCharm: Integrated Development Environment used for developing applications using the Python language.

GitHub: Web-based version control repository used to easily access and modify the code during its development.

PLY (Python Lex-Yacc): Parsing tool written in Python. It implements two modules called Lex and Yacc which provide a lexical analyzer and create a parser, respectively.

Arduino IDE:  Integrated Development Environment used for developing applications using the Arduino language. It was used to verify if the "ino" file was created correctly and if it was able to be uploaded to the Arduino.

## Test Methodology:

The testing was done during the development of the application and can be divided into two phases: the lexer and parser, and the code translation and upload. The lexical analyzer and parser were tested using the IDE terminal to send values chosen by the user. After making sure that it worked the input method was changed to read the contents of a text file. The code translation and upload was tested together in order to see if the translated code was implemented correctly in the Arduino.  

## Testing Sample Program:

![alt text](https://github.com/beniteza/LightUp/blob/master/Capture.PNG?raw=true "Code_Sample")