## Requirements

- [MySQL](http://dev.mysql.com/downloads/mysql/): Version >= 5.1
- [git](http://git-scm.com/)
- [libgit2](http://libgit2.github.com/): Release [0.20.0](https://github.com/libgit2/libgit2/tree/v0.20.0)

### Install Database

- [MySQL](http://dev.mysql.com/downloads/mysql/): Just download and follow the instruction, **REMEMBER** to create a database called `gogs`.
 
### Install other requirements
#### Max OS X

Assume you've installed [Homebrew](http://brew.sh/) already.

```
$ brew update
$ brew install git
$ brew install libgit2
```

#### Linux

```
$ sudo apt-get update
$ sudo apt-get install git
$ cd /etc
$ wget https://github.com/libgit2/libgit2/archive/v0.20.0.zip
$ unzip v0.20.0.zip && mv v0.20.0.zip libgit2
$ mkdir libgit2/build && cd libgit2/build
$ cmake ..
$ cmake --build . --target install
```

#### Windows(Not supported yet)

[Download and install git](http://git-scm.com/downloads)

## Install Gogs

- [Install from binary](Install-from-binary)
- [Install from source](Install-from-source)