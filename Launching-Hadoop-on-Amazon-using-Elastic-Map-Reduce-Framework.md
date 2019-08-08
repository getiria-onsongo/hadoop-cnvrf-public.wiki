Instructions for launching Hadoop cluster on Amazon for [Hadoop-CNV-RF](https://github.com/getiria-onsongo/hadoop-cnvrf-public). 

### Prerequisites
You will need an AWS account. See [AWS](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/) for details on setting up an account. 

### Setting IAM user and group. 

&nbsp;&nbsp;&nbsp;&nbsp; It is recommended that you do not use your AWS root account for analysis (see [Create Individual IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#create-iam-users) for details). Set-up an IAM group and IAM user to use. For this user-guide, we have set-up an IAM group named **EMRusers** and a user named **hadoop-cnv-rf**. Once you have your IAM group and user set-up, the instructions below will guide you through the process of launching a Hadoop cluster with dependency software installed.

#### IAM Group Permissions

&nbsp;&nbsp;&nbsp;&nbsp; To be able to launch a cluster, your IAM user (**hadoop-cnv-rf** in this user guide) will need certain permissions. These permission are granted through group membership (**EMRusers** in this user guide). Attach the following permissions to your IAM group: AmazonEC2FullAccess, IAMFullAccess, AmazonS3FullAccess, AmazonElasticMapReduceFullAccess). Access to EC2 and elastic map reduce is needed to create a Hadoop cluster. IAM access is need to create security groups for your Hadoop nodes. S3 access is needed to store results. Ability to store results in S3 is useful if you plan on using Hadoop-CNV-RF in a transitory setting where the cluster is ephemeral and gets shutdown after analysis is complete. Once the cluster is shutdown, you will lose all your data in the cluster. S3 provides long term storage. The image below shows a group with these permissions added. 
[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/iam_group.png|alt=IamGroup]]

#### Add IAM user to IAM group
Click the "Users" tab in your IAM group. You should have an option to add users to this group. Add the IAM user your created e.g., **hadoop-cnv-rf**. After adding the user, the user should be listed as shown below.

[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/userInGroup.png|alt=UserInGroup]]

#### Log into US West (Oregon) Region
&nbsp;&nbsp;&nbsp;&nbsp; The AMI image we have created with dependency software installed is in the US West (Oregon) region. You will need to use resources in this region in order to access it. NOTE: You can always copy this AMI and move it to another region. 

- Log out of AWS and log back in as the user you just created. 

- At the top right, next to **Support** click the drop down menu and select **US West (Oregon)** as shown below. 

[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/region.png|alt=region]]

#### Create a Key Pair
- At the top navigation bar click on **Services** then **EC2** as shown below.  
[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/ec2.png|alt=ec2Navigation]]

- A navigation bar should appear on the left side of the window labeled **EC2 Dashboard** (see image below). 

- Confirm you are in the US West (Oregon) region (**a**).

- Scroll down and click **Key Pairs** as shown below (**b**). You need to use a key pair for authentication in order to move files and get into your Hadoop cluster.  
[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/KeyPair.png|alt=KeyPair]]

- Click on "Create Key Pair" as shown below. 
[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/createKeyPair1.png|alt=CreateKeyPair]]

- A key pair will be created, and a file ending in **.pem** will automatically download to your machine. You will need to change permission on this .pem file to be able to use it. See [Error: Unprotected Private Key File](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/TroubleshootingInstancesConnecting.html#troubleshoot-unprotected-key) for details. 

### Setting Security Groups.
&nbsp;&nbsp;&nbsp;&nbsp; The easiest way to set up security groups for your Hadoop cluster is to launch a test Hadoop cluster and have the EMR framework create the security groups for you.  

- At the top left, click **Services** and then **EMR**.  

[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/emr.png|alt=emr]]

- Click **Create cluster**.  

[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/create.png|alt=create]]

- Click **advanced options**.  

[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/advanced.png|alt=advanced]]

- Click the drop down menu next to **Release** and select 5.13.0. We have tested Hadoop-CNV-RF on the 5.13.0 release.   

[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/release.png|alt=release]]

- De-select all of the software except Hadoop 2.8.3 (a) and click **Next** (b).   

[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/hadoop.png|alt=hadoop]]

- Change the **Root Volume Size** from the default (10GiB) to **20GiB**.

- When prompted to select image type, select **m5.xlarge**. Because this is a test instance, you can enter 0 for Core and Task instances. Increase EBS storage from the default (100GiB) to **200GiB** (a). Click **Next** (b).  

[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/imageType.png|alt=imageType]]

- Enter a name for your Hadoop cluster (a) and de-select the **Logging** and **Termination protection** options (b).   

[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/name.png|alt=name]]

- Click the drop down menu next to **Custom AMI ID** and enter the following 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; AMI ID: *ami-0b61279c5441fa56c* (a) and click **Next** (b).   

[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/ami.png|alt=ami]]

- Click the drop down menu next to **EC2 key pair** and select the name of the key you generated (a) and then click **Create cluster** (b).   

[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/select_key.png|alt=SelectKey]]

- You should get a message informing you the cluster is starting.   

[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/starting.png|alt=starting]]

- Wait until the cluster is up and running. Its status will change to **Waiting** (a). 

- Click the SSH link (b). This will give you instructions on how to log into your cluster. You will get a message asking you if you are sure you want to **..continue connecting..**. Type **yes** and ENTER.    

[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/waiting.png|alt=waiting]]

- If you get a connection timeout error similar to the one shown below, you will need to enable SSH connection in your master node security group.    

[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/error.png|alt=error]]

- If you get the error above, see [Allow SSH Connections to the Cluster From Your Client](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-gs-ssh.html) for instructions on enabling SSH connection to your Hadoop cluster. 

- Once you've successfully logged into your Hadoop cluster, you should see a message similar to the one below. 

[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/logged_in.png|alt=logged_in]]


- You are now ready to test [Hadoop-CNV-RF](https://github.com/getiria-onsongo/hadoop-cnvrf-public). Go to the [main page](https://github.com/getiria-onsongo/hadoop-cnvrf-public) for instruction on testing [Hadoop-CNV-RF](https://github.com/getiria-onsongo/hadoop-cnvrf-public).  