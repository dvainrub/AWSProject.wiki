I guess you have your own ways of debugging, I'll describe some possiblities you have for debugging this programas and in AWS:

### Logging into your instance
Let's say you are not sure if you instance was correctly initialized, want to check the scripts, etc. Just logging to you instance and check by yourself:

1. Open the command line from the folder where your .pem file is (in my case: first_instance_ds.pem)

2. Make your key private: `chmod 400 pem_file`
3. `ssh -i <key-file>.pem ec2-user@<instance-address or IP>` in my case `ssh -i first_instance_ds.pem ec2-user@54.86.11.176`

* If you are having troubles try: `ssh -vvv -i [your key name].pem ec2-user@[public DNS address of your instance].compute-1.amazonaws.com`

### 