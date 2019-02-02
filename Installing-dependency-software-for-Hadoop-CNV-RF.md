Instructions for installing dependency software on Hadoop nodes. 

### Prerequisites
Hadoop cluster running on Linux OS. 

### Installation
&nbsp;1. Install packages needed to install other software. 
```bash
$ sudo yum update
$ sudo yum groupinstall "Development Tools" -y
$ sudo yum install ncurses-devel zlib-devel bzip2-devel readline-devel wget -y

```


&nbsp;2. [R : version 3.0.0](https://cran.r-project.org/src/base/R-3/R-3.0.0.tar.gz).
```bash
# Install R version 3.0.0 
$ wget https://cran.r-project.org/src/base/R-3/R-3.0.0.tar.gz
$ tar xvzf R-3.0.0.tar.gz 
$ cd R-3.0.0
$ make
$ sudo make install
```
#### Required R packages
```bash
# NOTE: Later you will need to specify the location of your R packages in a config 
# file. Note the complete path to R_libs. This could be something 
# like /home/user_name/R_libs
```
&nbsp;&nbsp;&nbsp;2.1. [diptest: version 0.75-6](https://cran.r-project.org/src/contrib/Archive/diptest/diptest_0.75-6.tar.gz)
```bash
# Install R package diptest in directory named R_libs
$ wget https://cran.r-project.org/src/contrib/Archive/diptest/diptest_0.75-6.tar.gz
$ R CMD INSTALL -l /R_libs diptest_0.75-6.tar.gz
```
&nbsp;&nbsp;&nbsp;2.2.[randomForest: version 4.6-12](https://cran.r-project.org/src/contrib/Archive/randomForest/randomForest_4.6-12.tar.gz)
```bash
# Install R package randomForest in directory named R_libs
$ wget https://cran.r-project.org/src/contrib/Archive/randomForest/randomForest_4.6-12.tar.gz
$ R CMD INSTALL -l /R_libs randomForest_4.6-12.tar.gz
```


&nbsp;3. [bwa : version 0.7.12](https://sourceforge.net/projects/bio-bwa/files/bwa-0.7.12.tar.bz2).
```bash
# Install bwa version 0.7.12 
$ wget https://sourceforge.net/projects/bio-bwa/files/bwa-0.7.12.tar.bz2
$ tar -xvjf bwa-0.7.12.tar.bz2
$ cd bwa-0.7.12
$ make
$ sudo cp bwa /bin
```

&nbsp;4. [samtools : version 1.9](https://sourceforge.net/projects/samtools/files/samtools/1.9/samtools-1.9.tar.bz2).
```bash
# Install samtools version 1.9 
$ wget https://sourceforge.net/projects/samtools/files/samtools/1.9/samtools-1.9.tar.bz2
$ tar -xvjf samtools-1.9.tar.bz2
$ cd samtools-1.9
# During testing, samtools installation was failing on redhat without disabling lzma. 
# Try running ./configure and if that fails with "liblzma development files not found" error
# re-run ./configure with --disable-lzma
$ sudo ./configure --disable-lzma
$ sudo make
$ sudo make install
```

&nbsp;5. [bowtie2 : version 2.2.9](https://sourceforge.net/projects/bowtie-bio/files/bowtie2/2.2.9/bowtie2-2.2.9-source.zip).
```bash
# Install bowtie 2 version 2.2.9 
$ wget https://sourceforge.net/projects/bowtie-bio/files/bowtie2/2.2.9/bowtie2-2.2.9-source.zip
$ unzip bowtie2-2.2.9-source.zip
$ cd bowtie2-2.2.9
$ make
$ sudo make install
```

&nbsp;6. [bedtools : version 2.26.0](https://github.com/arq5x/bedtools2/releases/download/v2.26.0/bedtools-2.26.0.tar.gz).
```bash
# Install bedtools version 2.26.0 
$ wget https://github.com/arq5x/bedtools2/releases/download/v2.26.0/bedtools-2.26.0.tar.gz
$ tar -xvf bedtools-2.26.0.tar.gz
$ cd bedtools2
$ make
$ sudo make install
```

### Configuration tips. 
Hadoop-CNV-RF uses the map-reduce framework and in most hadoop clusters these jobs are run as YARN user. As a result, you will need software and any of the R packages accessible by all users. If you are just testing,
you can make folders world readable as shown below (assuming all your software is installed in the 
folder /software). 

```bash
# Change permissions so directories are accessible by
# all users including YARN.
sudo chmod -R 777 /software/R
sudo chmod -R 777 /software/bwa
sudo chmod -R 777 /software/samtools
sudo chmod -R 777 /software/bowtie2
sudo chmod -R 777 /software/bedtools
sudo chmod -R 777 /R_libs 
```

The above is NOT RECOMMENDED  on a production system. Your sys admin should be able to help you set the
correct permissions. 