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

5. Configure the Central EC2 Instance

