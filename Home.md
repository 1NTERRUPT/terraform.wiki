# Welcome
The 1NTERRUPT Treasure Hunt is our take on a capture-the-flag (CTF) game and the files here set up the entire environment. It's just called "terraform" here because, well, you know how it goes when you rush to get something done in the "dev" phase with every intention of updating it before it goes live, and then... it goes live. So, when references are made in this wiki to the Treasure Hunt repository, we mean the "terraform" repository.

Currently, the content for the Treasure Hunt itself is available only to our chapters and we provide the AWS credentials to be used. If you have your own AWS account, you can certainly clone what's available here and create your own content.

The basic steps are:

1. Clone the repository from GitHub
1. Modify the key variables files
1. Run Terraform
1. Run Ansible
1. Update the hosts file on the jumpbox
1. Have fun

# Getting started
We use Terraform and Ansible to build the infrastructure and then configure the instances, respectively. You do need Terraform to be installed locally, but you won't need Ansible installed.

## Technical requirements
We're assuming that you know some of the basics regarding AWS, git, etc., so the instructions are written accordingly. With each iteration of the wiki, we'll endeavor to be more prescriptive. Our goal is to make this as turnkey as possible.

Also, please note that these instructions have been written by and for Mac/Linux users, which should only affect the references to hidden directories. We will walk through these steps with a Windows machine at some point, but in the meantime, if you're not sure about file path reference or where the hidden directories should be on Windows, Google is your guide.

## Git
If you're here on GitHub, we'll assume that you have git installed and know how to clone this repository. We'll refer to the root directory of the Treasure Hunt repository as **[ROOT]** from here on out.

Create a directory somewhere on your machine and enter the command: `git clone https://github.com/1NTERRUPT/terraform.git`

That will create a directory called "terraform," which will include all of the content here on GitHub.

### Edit the variables files
This is when you need to customize the Terraform **variables.tf** file and the Ansible **common.yml** file. You'll find the **variables.tf** file in the `[ROOT]` directory and **common.yml** in `[ROOT]\ansible\global_vars` directory.

Be sure to read the comments in those files as those are the most current instructions on what can be modified, what can't, and how they're all used.

## Amazon Web Services (AWS)
### AWS credentials
Create a file called **credentials**, with no file extension, and place it in a hidden directory called **.aws** in the root of your home directory, if it doesn't already exist. This file is referenced by Terraform and the credentials used to stand up the AWS environment.

The file should look something like this:

    [default]
    aws_access_key_id=[20-character_string]
    aws_secret_access_key=[40-character_string]

A couple notes on AWS credentials:
* If you have only one account that you work with, then stick with the [default] profile name. The [default] profile is used by... wait for it... default;
* If you have multiple AWS accounts or sets of credentials, then each profile will need a unique name to identify which credentials are which and you will need to specify the appropriate profile for Terraform to use. That's done in the **variables.tf** file found in [ROOT].
### AWS keys
A .pem file is needed in order to ssh into the Treasure Hunt environment and to start the Ansible process once the Terraform portion has completed. We provide these files to our chapters directly. Save the .pem file to your hidden .ssh directory at the root of your home folder.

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
One of the instances created by Terraform is called _backstage_, and this instance is the central configuration server from which Ansible is run to install software, users, create and populate directories, etc., on all of the EC2 instances. 

First run the script below copy your AWS config file to the _backstage_ instance. The script will ask you for your config file name and for the file name of your .pem file in order to ssh in. You should only need to run this script once:

`./backstage_creds.sh`

To ssh into the environment any other time, you can run `./backstage_ssh.sh`. The script will prompt you for the name of your ssh key, include the file extension.

Change directories to the ansible directory, run the following script, and provide the Ansible vault password when prompted:

`bash startStartAnsible.sh`

This will initiate the Ansible process and will take about 20 minutes or longer to run, depending on how many teams you have.

## Update the jumpbox's hosts file
We use ".test" domains to keep as much traffic as possible contained within the Treasure Hunt environment, which has some name resolution consequences. When the Ansible main playbook completes, there will be a file called _all_hosts_ in the ansible directory on the backstage server. The contents of that file need to be appended to the jumpbox's /etc/hosts file. If you have multiple instances of the jumpbox, then be sure to follow these steps for all of them.

- `scp all_hosts team00.events.1nterrupt.com:`
- Answer "yes" to the prompt about accepting the ssh key from the jumpbox instance
- `ssh team00.events.1nterrupt.com`
- `sudo su`
- `cat all_hosts >> /etc/hosts`

Please note the ":" at the end of the `scp` command and the double ">" in the `cat` command. If you use only a single ">", then you will overwrite the contents of the existing hosts file.