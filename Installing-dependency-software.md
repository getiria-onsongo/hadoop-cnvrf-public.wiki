### Prerequisites

These instructions are for installing dependency software on a Linux machine. 

### Installation

* [R 3.0.0](https://cran.r-project.org/src/base/R-3/R-3.0.0.tar.gz).
```bash
$ wget https://cran.r-project.org/src/base/R-3/R-3.0.0.tar.gz
$ tar xvzf R-3.0.0.tar.gz 
$ cd R-3.0.0
$ sudo yum groupinstall "Development Tools"
$ sudo yum install ncurses-devel zlib-devel readline-devel
$ make
$ sudo make install
```
#### Required R packages