# Stanford Libraries / Tweet Analysis

To analyze the tweets, we are going to use [Stanford CoreNLP](http://nlp.stanford.edu/software/corenlp.shtml). We are going to perform 2 types of analysis:
* _Sentiment Analysis:_ Given a text find out its sentiment; whether what the text is saying is positive/negative/neutral. The tool gives a score between 0 = very negative up to 4 = very positive.
* _Named Entity Extraction:_ Given a text extracts the entities of the text together with their entity type (e.g. Obama:Person)

We need the following libraries for this task:
* [ejml-0.23.jar](http://repo1.maven.org/maven2/com/googlecode/efficient-java-matrix-library/ejml/0.23/ejml-0.23.jar)
* [stanford-corenlp-3.3.0.jar](http://repo1.maven.org/maven2/edu/stanford/nlp/stanford-corenlp/3.3.0/stanford-corenlp-3.3.0.jar)
* [stanford-corenlp-3.3.0-models.jar](http://repo1.maven.org/maven2/edu/stanford/nlp/stanford-corenlp/3.3.0/stanford-corenlp-3.3.0-models.jar)
* [jollyday-0.4.7.jar](http://garr.dl.sourceforge.net/project/jollyday/releases/0.4.7/jollyday-0.4.7.jar%7C)


### The code
Take a look at the worker's code to see how we use the library in order to make the Sentiment Analysis and Entity Extraction