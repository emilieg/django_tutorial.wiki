Use a git repository to share code between your local machine and EC2 instance. There are also other ways to upload a files to EC2, but VCS will keep track of all code and dependencies. 
Make sure that your local machine and EC2 instance are synched/use same code. 

Current set up:
Local Development: Windows Machine, Django & Python
EC2: Amazon Linux, Django & Python

These are the steps to set up Django to run on an EC2 instance:
- make sure your EC2 instance is up and running
- edit Django settings.py file 
  
=> ALLOWED_HOSTS=['ec2-XXXIP.compute.amazonaws.com', '127.0.0.1']
  
=> the first part is the EC2 IP address, replace with yours if different
  
=> DO NOT ENTER HTTP AS PART OF URL! 
- push up the code 
- pull down the code on your EC2 instance 

- on command prompt of your local machine type in the following command: 
    > python manage.py runserver
- navigate to http://127.0.0.1:8000 in your browser 
  => this will confirm that the app is running in your local environment 

- connect from your local machine to your EC2 instance via Putty (Hostname or IP address: ec2-user@EC2_IP_address)
- on the Putty command line enter the following command:  
    > python manage.py runserver 'ec2-XXXIP.us-west-2.compute.amazonaws.com:8000'
- navigate to http://ec2-XXXIP.us-west-2.compute.amazonaws.com:8000 in your browser
    
 => this will confirm that the app is running on EC2

