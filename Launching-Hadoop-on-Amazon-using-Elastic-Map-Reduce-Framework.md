Instructions for launching Hadoop cluster on Amazon for [Hadoop-CNV-RF](https://github.com/getiria-onsongo/hadoop-cnvrf-public). 

### Prerequisites
You will need an AWS account. See [AWS](https://aws.amazon.com/premiumsupport/knowledge-center/create-and-activate-aws-account/) for details on setting up an account. 

### Setting IAM user and group. 

It is recommended that you do not use your AWS root account for analysis (see [Create Individual IAM Users](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html#create-iam-users) for details). Once you have your IAM user credentials, you will need to set up a group with the appropriate permissions to launch a Hadoop cluster. The instructions below will guide you through the process. 