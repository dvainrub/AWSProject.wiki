# Running the Application
The application should be run as follows:
> java -jar yourjar.jar inputFileName outputFileName n [terminate]

The worker should run as follows:

> java -cp .:yourjar.jar:stanford-corenlp-3.3.0.jar:stanford-corenlp-3.3.0-models.jar:ejml-0.23.jar:jollyday-0.4.7.jar -jar yourjar.jar 

where:

* _yourjar.jar_ is the name of the jar file containing your code (do not include the libraries in it when you create it).
* _inputFileName_ is the name of the input file (file with a tweet in every line).
* _outputFileName_ is the name of the output file (html with the processed tweet in every line).
* _n_ is: workers - files ratio (how many tweets per worker).
* _terminate_: (optional) if you want to terminate the manager


**Example**:
* Download the local application to your directory: https://s3.amazonaws.com/applicationcode-ds-151-elidor/localapp.jar
*  -Run the following command: java -jar localapp.jar inputFileName outputFileName n [terminate]

### Input:
Each line in the input file contains a tweet extracted from twitter.

* [Example input File 1:](http://www.cs.bgu.ac.il/~dsps151/wiki.files/tweet-10-Text.txt) (15 tweets)
* [Example input File 2:](http://www.cs.bgu.ac.il/~dsps151/wiki.files/tweets-3-Text.txt) (1000+ tweets)

### Output:
The output is an HTML file containing a line for each tweet. The format of each line is as follows: 
> "tweet colored according to sentiment" [list of entities with their types separated by a comma]. 

The color of a tweet text, is determined by the sentiment analysis score, as follows:

0 = DarkRed
1 = Red
2 = Black
3 = LightGreen
4 = DarkGreen

* [Example Output File 1:](http://www.cs.bgu.ac.il/~dsps151/wiki.files/tweetsWithSentiment.html)