### Download fasta files from UCSC. 
A copy of the reference genome needs to be distributed to all cluster node. This pipeline uses BWA and Bowtie2, both of which require 
the reference genome (fasta file) to be indexed. Below are instructions for indexing a reference genome using both BWA and 
Bowtie2. For convenience, both indices will be stored 
in the same folder. NOTE: The same steps can be used to index a custom reference genome. 

Since we will be using BWA and Bowtie2 to create these indices, the easiest approach is to log into your master node. It should have BWA and 
Bowtie2 installed. 

* Make sure you have ftp installed. If not, use the command below to install ftp. 

```bash
$ sudo yum install ftp -y
```

Before you download hg19, make sure you have enough space on your machine. If you used instructions in [launching hadoop on Amazon using EMR](https://github.com/getiria-onsongo/hadoop-cnvrf-public/wiki/Launching-Hadoop-on-Amazon-using-Elastic-Map-Reduce-Framework) to start
your cluster, the default user (**hadoop**) is mounted on the root volume which is 20GB and not enough disk space to index the genome. The steps
below illustrate how to switch to the mounted drive (**mnt**) with the 200GB specificied when launching the cluster. 

* Switch to the mounted EBS 
```bash
$ cd /mnt
```

* Create a directory to hold the genome files and move into that directory. 
```bash
$ mkdir hg19
$ cd hg19
```

Use the steps below to download hg19 fasta file from [UCSC](http://hgdownload.cse.ucsc.edu/downloads.html). These 
instructions have been pulled from [this link]((http://hgdownload.cse.ucsc.edu/goldenPath/hg19/bigZips/)). 

* FTP to hgdownload.soe.ucsc.edu. You will prompted to enter a username and password. The username is **anonymous** and the password is 
your email address.

```bash
$ ftp hgdownload.soe.ucsc.edu
```
* Once you've successfully logged in, move to the directory containing the fasta files. 
```bash
ftp> cd goldenPath/hg19/bigZips 
```
* Get fasta files for all the chromosomes. If asked whether you want to download files, type Y and press enter. 

```bash
ftp> mget chromFa.tar.gz chromFa.tar.gz  
```

* Once the download is complete, exit the ftp shell. 
```bash
ftp> exit
```

Below is a screenshot of a successful download. 
[[https://github.com/getiria-onsongo/hadoop-cnvrf-public/blob/master/userguide/ftp_one.png|alt=GetGenome]]


### Index reference genome 
* Uncompress the fasta files. 
```bash
$ tar -zxvf chromFa.tar.gz
```

* Combine individual fasta (.fa) files into a single fasta file (hg19.fa). 
```bash
$ cat chr1.fa chr2.fa chr3.fa chr4.fa chr5.fa chr6.fa chr7.fa chr8.fa chr9.fa \
chr10.fa chr11.fa chr12.fa chr13.fa chr14.fa chr15.fa chr16.fa chr17.fa chr18.fa \
chr19.fa chr20.fa chr21.fa chr22.fa chrM.fa chrX.fa chrY.fa > hg19.fa
```

* Create a directory to hold the indices. 
```bash
$ mkdir hg19_index
```

* Move the single fasta file (hg19.fa) into the directory you just created.   
```bash
$ mv hg19.fa hg19_index
```

* Move to the directory containing the single fasta file.   
```bash
$ cd hg19_index
```

* Create Bowtie2 index.   **NOTE:** creating a Bowtie2 index for the whole human genome takes 
a while. About 2 hours on a machine with 4 cores and 16GB of RAM. **Fortunately**,
we only need to do this **once**. 
```bash
$ bowtie2-build hg19.fa hg19
```

* Create BWA index. This will take about XX hr on a machine with 4 cores 
and 16GB of RAM.  Similar to the other indices, you only need to do this once. 
```bash
$ bwa index -a bwtsw hg19.fa 
```

* Create Samtools index. This should only take a few minutes. 
```bash
$ samtools faidx hg19.fa 
```

### Archive index files for future usage
To avoid having to create indices every time you use the software, follow the steps below to 
archive your indices. 

* Move one directory up. 
```bash
$ cd ..
```

<!--
* Move one directory up and remove sequence file from index folder. 
```bash
$ cd ..
$ mv hg19_index/hg19.fa hg19.fa
```
--> 

* Compress folder containing indices

```bash
$ tar -zcvf hg19_index.tar.gz hg19_index
```

* Save a copy of the compressed folder to your local machine. Notice the dot (.) at the end. The compressed folder will be a little over 8GB in size. The transfer might take some time depending on your internet connection. If you have a wired connection, it is recommended you use it instead of wireless. You can either use scp or rsync (rsync is more secure).

```bash
$ scp -i myPrivateKey.pem hadoop@xxx.us-west-2.compute.amazonaws.com:/mnt/hg19/hg19_index.tar.gz .
```

```bash
$ rsync -avz -e "ssh -i myPrivateKey.pem" hadoop@xxx.us-west-2.compute.amazonaws.com:/mnt/hg19/hg19_index.tar.gz .
```

* Use rsync to copy the compressed folder from your local machine to the instance.
```bash
$ rsync -avz -e "ssh -i myPrivateKey.pem" hg19_index.tar.gz hadoop@xxx.us-west-2.compute.amazonaws.com:/mnt/hadoop-cnvrf-public/hg19
```