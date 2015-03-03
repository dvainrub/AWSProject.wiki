1. The application isn't scalable. The manager keeps **in memory** a Data Structure for every local application that keeps track of all the processed tweets, therefore, if the amount of tweets auments significantly, the manager's memory wont be able to handle all of them. 

   * **Solution** (not applied yet)**:** keep track of the processed tweets by saving them into a file in S3 insted of saving them in the RAM.

2. Insecure. We pass the AWS credentials to the EC2 instances in an insecure way (hard-coded)

   *  **Solution** (not applied yet)**:** there are many options [(Check this link for IAM Roles)](http://blogs.aws.amazon.com/security/post/Tx1XG3FX6VMU6O5/A-safer-way-to-distribute-AWS-credentials-to-EC2), one of them is to compress the jar files in a password protected zip file but this is also not 100% secure