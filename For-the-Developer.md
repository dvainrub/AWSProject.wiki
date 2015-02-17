# For the Developer
Step by step on how to keep, change and update the code and files:

### Whats is the staticVars file?
here you can see all the buckets's names, instance key name, delimeters, etc. Feel free to change them for anything you want

### Changing the code of _LocalApplication/Manager/Worker_:
Everytime you change the LocalApplication.java, Manager.java or Worker.java files you should upload the jar of the file changed (What's inside each jar? Keep reading) to the bucket you decided (in my case "applicationcode-ds-151-elidor") and make them public(!)

### Changing the code of _staticVars/AWSObject_:
Everytime you change these files, you have to upload the jar of **all** the files (Local,Manager & Worker)

### Changing the code of _LocalApplicationDataStructure/textToHtml_:
* If you change LocalApplicationDataStructure.java just upload the jar of the manager again.
* If you change textToHtml.java just upload the jar of the localApplication again.

### Changing the scripts
You can change mangerscript.txt or workerscript.txt, just make sure you uptade the jar of the file changed

### What's inside each jar and how to create them?
First let's answer the how:

1. If you are using eclipse, export the code as a runnable jar file

2. Open the jar file with an Archive Explorer (like winrar) and remove the 4 stanford libraries (ejml, jollyday, stanford, standford-core) (and any other unneccesary files -described in the next line)

What's inside each jar?
For simplicity I'll just tell you what isn't there, in other words, what are the files you should delete from each jar:
For every jar remove the 4 stanford libraries (ejml, jollyday, stanford, standford-core)
* **LocalApplication.jar** LocalApplicationsDataStructure.java, Manager.java, Worker.java
* **Manager.jar** Worker.java, LocalApplication.java, textToHtml.java
* **Worker.jar** LocalApplicationsDataStructure.java, Manager.java, LocalApplication.java, textToHtml.java
