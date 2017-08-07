# Station files
Stations are divided into two different categories: those defined by users and those that come with the program. They are all stored in a file in which each line represents different station. Storing format is JSON. It should contain 4 fields:
* ```favorite (bool)``` indicates whether user added this station to his favorite
* ```ip (string)``` station ip
* ```name (string)``` station name
* ```user_defined (bool)``` indicates whether it was added by user or came with a program  
Example of such line:  
```JSON
{"favorite":false,"ip":"http://5.39.71.159:8430","name":"DI Radio Digital Impulse - ATG Trance","user_defined":false}
```  
File example: 
### stations.data 
```JSON
{"favorite":false,"ip":"http://5.39.71.159:8430","name":"DI Radio Digital Impulse - ATG Trance","user_defined":false}
{"favorite":false,"ip":"http://5.39.71.159:8430","name":"DI Radio Digital Impulse - ATG Trance","user_defined":false}
{"favorite":false,"ip":"http://5.39.71.159:8430","name":"DI Radio Digital Impulse - ATG Trance","user_defined":false}
```  


This file should be stored directly with executable.