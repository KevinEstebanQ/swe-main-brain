Instance ID

[i-097c5c2cdf6ca4983](https://us-east-2.console.aws.amazon.com/ec2/home?region=us-east-2#InstanceDetails:instanceId=i-097c5c2cdf6ca4983) (my-test-instance)

2. Open an SSH client.

3. Locate your private key file. The key used to launch this instance is test-pair.pem

4. Run this command, if necessary, to ensure your key is not publicly viewable.
chmod 400 "test-pair.pem"

9. Connect to your instance using its Public DNS:
ec2-52-15-74-19.us-east-2.compute.amazonaws.com

Example:

ssh -i "test-pair.pem" ubuntu@ec2-52-15-74-19.us-east-2.compute.amazonaws.com