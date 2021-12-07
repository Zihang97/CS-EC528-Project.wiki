If you want to rebuild our platform based on our codes by yourself, these deployment instructions are for you.

## Creating your central ec2 instance
1. Clone our Github repository

    `git clone https://github.com/Zihang97/CS-EC528-Project.git`

2. Install Terraform
    
    [Installation Instructions](https://learn.hashicorp.com/tutorials/terraform/install-cli)
    
    Follow the official documentation for your operating system.

3. Install and Configure the AWS CLI

   [AWS CLI Guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html)

   Follow the official documentation to install and configure the AWS CLI.

3. Run the admin_script Terraform script

   * `cd CS-EC528-Project/Terraform/admin_script`
   * `terraform init`
   * `terraform plan`
   * `terraform apply`

   This script will create the Central EC2 Instance on which the Web UI is hosted. 

   The process should take about 3 minutes to complete. You can check the status of your deployment in more detail through the AWS Web Console.

   Remember to run `terraform destroy` once you are done using this cloud infrastructure.

4. SSH into the Central EC2 Instance

   Once the Terraform script completes execution, it will provide two outputs:
   1. Command to SSH into the instance via a public key stored as a pem file. 
   2. Command to SSH into the instance via a UNIX user
      * Username: admin
      * Password: password1

   Whichever method you choose, please change the password of the admin UNIX user by using the UNIX `passwd admin` command. 

## Deploying WebUI and terraform
1. Transfer folder `WebUI` in our project to your central ec2 instance

    There are multiple ways to do that and here are two tutorials recommended.

    [SCP/ FileZilla](https://angus.readthedocs.io/en/2014/amazon/transfer-files-between-instance.html)

    [AWS Offical Guide](https://docs.aws.amazon.com/transfer/latest/userguide/transfer-file.html)

2. Install necessary libraries

    There are some libraries that you should install manually.

    `pip3 install pymysql arc4 flask boto3`

3. Install necessary applications
    
    You also need to install terraform and mysql. Here are the tutorials:

    [Terraform Installation](https://learn.hashicorp.com/tutorials/terraform/install-cli)

    [MySQL Installation](https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-ubuntu-20-04)

4. Add a secret for AES Encryption
    
    Enter any secret you want for AES Encryption in `encryptpwd.py` file.

5. Configure MySQL

    * create a mysql user named `test` and put your password to `test` user in `database.py` file
    * create database `cloud_platform` manually
    * create table `user` in `cloud_platform` database

        `create table user (username varchar(40), password varchar(40);`

6. Run WebUI script

    `python3 cloudplatform.py`

    The website will be available at `http://<your central ec2 public ipv4 ip>:5000/`


    

