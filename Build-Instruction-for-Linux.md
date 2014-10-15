Verse server can be build simply using following commands:

```bash
mkdir buiild
cd build
cmake ../
make
sudo make install
```

Unfortunately most of libraries will not be found. It is OK, because almost all libraries used by Verse are optional and bare variant of Verse could be build. Following HOWTO can you help you to install all optional libraries at Linux distributions (only Fedora at this moment).

## Fedora

Most of libraries and developer tools could be installed from repositories. This part is Work in Progress!

```bash
su -
yum -y install git cmake clang doxygen python-devel.x86_64 \
check.x86_64 check-devel.x86_64 iniparser.x86_64 \
iniparser-devel.x86_64 openssl-libs.x86_64 \
openssl-devel.x86_64 scons.noarch
```

Some libraries are not part of repository and have to be compiled from source code:

* WSLay: https://github.com/jirihnidek/wslay
* Python 3.4: http://python.org
* MongoDB C-Driver: https://github.com/mongodb/mongo-c-driver

### WSLay Library

To download and build WSLay library type following commands:

```bash
git clone git@github.com:jirihnidek/wslay.git
cd wslay
mkdir build
cd build
cmake ../
make
sudo make install
```

### Python 3.4

Python 3.4 is quite new version of Python 3.x. Thus, it is not included in Fedora 20 repository and has to be compiled from source code. Download source code from http://python.org, unpack it and type following commands:

```bash
./configure --prefix=/opt/py34 --enable-shared
make
sudo make install
sudo echo "/opt/py34/lib/python3.4/" >> /etc/ld.so.conf.d/python34.conf
sudo ldconfig 
```

> Note: Python version 3.4 is required, because Blender Add-On requires this version: https://github.com/verse/verse-blender

### MongoDB C Driver

MongoDB C driver has to be compiled from source code too. Version 0.81 of mongo-c-driver is supported, because API of this library is WIP. To build this library type following commands:

```bash
git clone https://github.com/mongodb/mongo-c-driver.git
cd mongo-c-driver
git checkout v0.8.1
scons
sudo scons install
``` 