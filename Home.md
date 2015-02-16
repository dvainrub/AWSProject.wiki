# **Amazon Web Services Project**

### _What is the project all about?_
This is a little project where we experiment with the power of the cloud services using Amazon Web Services suchs as SQS, EC2 and S3.

### _So what are we going to do?_
**Use-Case:** 

1. User starts the application and supplies as input a file with tweets, an integer n stating how many tweets/messages per worker, and an optional argument terminate, if received the local application sends a terminate message to the Manager.
2. User gets back an html file containing the tweets with their sentiment and the extracted entities.

**The basics of the project:** 
* We upload a file full of tweets to S3. 
* A server instance in EC2 will download the file and extract each tweet to send it to some "workers" that will analyze the tweets (sentiment analysis and entity extraction) and send a response with the help of the SQS services. 
* When all the tweets from a file are processed, the server builds an HTML file summary and sends the file to the user. 
* For the full detaills read: [System Architecture](https://github.com/dvainrub/AWSProject/wiki/System-Architecture).

### _Goals of the project:_
* Step by Step guide for creating you first AWS account, install the plugins adn manage your credentials
* Learn how to create and manage EC2 instances
* Learn how to use S3 services for storage and SQS for message-passing
* Of course all we be explained and with java examples
* How to manage your credentials, scale your app, run scripts on newly created instances, and some other cool stuff


### _Why?_
1. This is an assignment given in the elective course "Distributed Systems" from Ben Gurion Univeristy, you can see the full description here: http://www.cs.bgu.ac.il/~dsps151/Assignments/Assignment_1

## _Index:_