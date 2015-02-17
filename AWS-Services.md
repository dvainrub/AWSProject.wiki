Let's take a look at wich services we are using and how is the communication process in each of them + how to change this in the code:

_**NOTE: All the services are being created in N. Virginia so make sure you are looking at this section in you AWS Console**_

### Credentials
You credentials must be stored inside your **.aws** folder, in the **"credentials"** file.
It looks something like this:
> [default]

> aws_access_key_id=AAAAA4AAAAAAAAAA

> aws_secret_access_key=hOf4basdawQQsdaxdas5asd7cas

Those are going to be neccesary for working with AWS and will be called every time we create a new AWS Object
 `AWSCredentials credentials = new ProfileCredentialsProvider().getCredentials();`

In case you prefer to hard-code (it's unsafe!) the credentials you can instead use:
`BasicAWSCredentials credentials = new BasicAWSCredentials("AAAAA4AAAAAAAAAA", "hOf4basdawQQsdaxdas5asd7cas");`

### Instance Key
* **INSTANCE_KEY_NAME = "first_instance_ds"**; This is the key name of the .pem file that contains identifiers to access the instances on aws. 

### EC2 instances
* 1 Manager (in my case: _imageid: ami-b66ed3de, type: small_)
* Some workers (in my case: _imageid: ami-b66ed3de, type: small_)

### S3 Storage
Those name are defined in the _staticsVar.java_ file, feel free to change them as you want:
* **INPUT_BUCKET_NAME = "input-bucket-ds-151-elidor"**; Each localApplication uploads the input file to this bucket, and the manager then downloads and deletes it.
* **OUTPUT_BUCKET_NAME = "output-bucket-ds-151-elidor"**; The manager uploads to this bucket every file after it was proccesed with the name of the localApplication it corresponds, the corresponding localApp downloads its file from here.
* **APPLICATION_CODE_BUCKET_NAME = "applicationcode-ds-151-elidor"** Bucket with all the jars and scripts
You should change the policy of the bucket so all items in it are public if you want to simplify your work! example:

`  {`

`  "Id": "Policy1424209498483",`

`   "Statement": [`

`     {`

`       "Sid": "Stmt1424209492671",`

`       "Action": [`

`         "s3:GetObject"`

`      ],`

`       "Effect": "Allow",`

`       "Resource": "arn:aws:s3:::applicationcode-ds-151-elidor/*",`

`       "Principal": "*"`

`     }`

`   ]`

` }`

### SQS Queue
Those name are defined in the _staticsVar.java_ file, feel free to change them as you want:

* **URL_INPUT_QUEUE_NAME = "urlInputQueue"**; Every local application sends to this queue the S3 URL where the inputfile resides.
* **URL_OUTPUT_QUEUE_NAME = "urlOutputQueue"**; The manager sends here two type of messages:
    * URL of the outputfile uploaded to S3
    * a TERMINATE message (the local application that sent a "termiante" order is waiting for this message in order to terminate the manager, this is sent by the manager after all the tweets had been processed)
* **RAW_TWEETS_QUEUE_NAME = "rawTweetsQueue"**; The manager reads every tweet from an input file and sends each as a message to this queue, the workers read from here.
* **PROCESSED_TWEETS_QUEUE_NAME = "processedTweetsQueue"**; After the worker processes the tweet, it sends to this queue the original tweet + the result. The manager takes the proccessed tweets from here.