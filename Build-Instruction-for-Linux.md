Verse server can be build simply using following commands:

```bash
mkdir buiild
cd build
cmake ../
make
```

Unfortunately most of libraries will not be found. It is OK, because almost all libraries used by Verse are optional and bare variant of Verse could be build. Following HOWTO can you help you to install all optional libraries at Linux distributions.

## Fedora

Most of libraries and developer tools could be installed from repositories. This part is Work in Progress!

```bash
su -
yum -y install git cmake clang doxygen python-devel.x86_64 check.x86_64 \
check-devel.x86_64 iniparser.x86_64 iniparser-devel.x86_64 \
openssl-libs.x86_64 openssl-devel.x86_64
```

Some libraries are not part of repository and have to be compiled from source code:

* WSLay: https://github.com/jirihnidek/wslay
* Python 3.4: http://python.org
* MongoDB C-Driver: https://github.com/mongodb/mongo-c-driver
