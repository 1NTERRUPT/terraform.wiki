# Welcome
The 1NTERRUPT Treasure Hunt is our take on a capture-the-flag (CTF) game and the files here set up the entire environment. It's just called "terraform" here because, well, you know how it goes when you rush to get something done in the "dev" phase with every intention of updating it before it goes live, and then... it goes live. So, when references are made in this wiki to the Treasure Hunt repository, we mean the "terraform" repository.

You will need an AWS account of your own in order to run the Treasure Hunt. We do provide hosting for our chapters, so provide those accounts.

There are two key files that you'll need to customize for your particular set up, which will be addressed in this wiki:

* The Terraform variables.tf file
* The Ansible common.yml variables file

# Getting started
The environment is configured for use in the cloud using Amazon Web Services (AWS), so it will be necessary for you to have an AWS account. We also use Terraform and Ansible. While you'll need Terraform installed locally, you won't need Ansible installed.

## Technical requirements
We're assuming that you know some of the basics regarding AWS, git, etc., so the instructions are written accordingly. With each iteration of the wiki, we'll endeavor to be more prescriptive. Our goal is to make this as turnkey as possible.

Also, please note that these instructions have been written by Mac/Linux users, which should only affect the references to hidden directories. We will walk through these steps with a Windows machine at some point, but in the meantime, if you're not sure about file path reference or where the hidden directories should be on Windows, Google is your guide.

## Git
If you're here on GitHub, we'll assume that you have git installed and know how to clone this repository. We'll refer to the root directory of the Treasure Hunt repository as [ROOT] from here on out.

## Amazon Web Services (AWS)
### AWS credentials
Create a file called **credentials**, with no file extension, and place it in a hidden directory called **aws** in the root of your home directory, if it doesn't already exist. This file is referenced by Terraform and the credentials used to stand up the AWS environment.

The file should look something like this:

    [default]
    aws_access_key_id=[20-character_string]
    aws_secret_access_key=[40-character_string]

A couple notes on AWS credentials:
* If you have only one account that you work with, then stick with the [default] profile name. The [default] profile is used by... wait for it... default;
* If you have multiple AWS accounts or sets of credentials, then each profile will need a unique name to identify which credentials are which and you will need to specify the appropriate profile for Terraform to use. That's done in the variables.tf file found in [ROOT].
### AWS keys
You will need a .pem file in order to ssh into the Treasure Hunt environment to start the Ansible process once the Terraform portion has completed. You create the key by logging into the AWS console -> EC2 Dashboard and clicking the key pairs link. Click the Create Key Pair button to, logically enough, create the key pair. Download this .pem file to your hidden ssh directory at the root of your home folder.

## Terraform
Terraform is available for free from Hashicorp and it's what we use to stand up the framework of the Treasure Hunt's infrastructure, which includes the AWS infrastructure (VPCs, EC2 instances, subnets, routing, domains, etc.) and the initial installation of the operating systems for the EC2 instances. 
### Configuration
Install Terraform and initialize it in the [ROOT] directory by running `terraform init`.

As mentioned above, the **variables.tf** file in [ROOT] is one of two important variable files that you'll need to customize. Instructions on how to modify the file are included in the file.
### Running Terraform
Run the following from the [ROOT] directory:

`terraform validate`

`terraform plan`

`terraform apply`

## Ansible
One of the instances created by Terraform is called _backstage_, and this instance is the central configuration server from which Ansible is run to install software, users, create and populate directories, etc., on all of the EC2 instances. To get there, you'll need to ssh in:

`ssh -i ~/.ssh/[key.pem] ubuntu@[ip_address_of_backstage_server]` - Substitute the key file name for the name of the .pem file you created above, and substitute the IP for the one that was assigned to _backstage_ or, you can use the domain name with a domain that you own.

Change directories to the > ansible directory and run the following:

`ansible-playbook -i ec2.py utilitel.yml`

This will initiate the Ansible process and will take about 20 minutes to run.