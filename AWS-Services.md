# AWS Services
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

### EC2 instances


### S3 Storage

### SQS Queue
