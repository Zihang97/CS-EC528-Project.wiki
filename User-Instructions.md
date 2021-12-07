These instructions are for users that want to use our platform.

Our website is available at `http://3.19.240.245:5000/` (Currently AWS seems crashed and we'll rerun our scripts once AWS recovers)

### Register
First you need to create an account on our website.
<p>
  <img src='https://github.com/Zihang97/CS-EC528-Project/blob/main/Images/register.PNG' width=1000>
</p>

### Login
After registration, you can enter your username and password to log in.
<p>
  <img src='https://github.com/Zihang97/CS-EC528-Project/blob/main/Images/login.PNG' width=1000>
</p>

### Manage you pipelines
After logging in you'll be redirected to main page. In this page you can create new pipeline and manage existing pipelines.

(When creating new pipeline please only choose 1 CPU, 1 GB memory and 8 GB storage because this is the configuration for AWS free tier)

(And please don't create more than 1 pipeline as AWS free tier only allow us to manage two ec2 instance and one is our central ec2)

(please save our wallet <3)
<p>
  <img src='https://github.com/Zihang97/CS-EC528-Project/blob/main/Images/mainpage.PNG' width=1000>
</p>

### Connect to your pipeline
You can connect to your pipeline by running following command in your console:

`ssh <DNS value shown in the page>`

And the default password is `password1`, please change it after connection.

You can change password by entering command `passwd <username>` 


### User tool we provided
Data transformation tools are python scripts that you can run directly and follow prompts.

S3 bucket access tool is a python module that you can import when writing python codes. It provides three functions to list, upload and download your bucket.