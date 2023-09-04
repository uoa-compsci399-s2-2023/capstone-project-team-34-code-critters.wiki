## AWS Deployment
Requirements: OpenSSH, Docker


### Tutorial (No ECR)
#### Setting up AWS
1. Set up EC2 Instance
   - Amazon Linux
   - Tested using t2.micro instance though others should work
   - Generate or use a existing OpenSSH .pem Key pair
   - Edit the Network Inbound Security Group Rules to add rule as follows
     - ```Custom TCP``` with Port range ```6789``` with ```0.0.0.0/0``` Source
   - Configure the Storage to contain at least 10gb storage
   - Launch the instance
2. Set up Docker
   - SSH into the AWS Instance
      - In the Instance Information press the ```Connect``` button
      - Go to the ```SSH client``` tab
      - Copy the Public DNS 
      - SSH into the instance using a command similar to the example
      - ```ssh -i {keyfile}.pem ec2-user@{public DNS}```
   - Install Docker
      - ```sudo yum install -y docker```
   - Add Docker access to your user
      - sudo groupadd docker
      - sudo gpasswd -a ${USER} docker
      - sudo service docker restart
   - Exit the instance using ```exit``` (This is to refresh your permissions)
#### Importing Image to AWS
1. Build Docker Image
2. Export Docker Image
   - ```docker save {image-name} -o {image-export-name}.tar```
3. Transfer the Image to AWS
   - ```scp -i {keyfile}.pem {path to image-export-name.tar} ec2-user@{public DNS}:{image-export-name.tar}```
4. SSH into AWS 
   - ```ssh -i {keyfile}.pem ec2-user@{public DNS}```
5. Load the Image from the file
   - ```docker load < {image-export-name.tar}```
#### Running Backend on AWS
In a SSH instance, run the docker image
 - ```docker run -p 6789:6789 {image-name}```


