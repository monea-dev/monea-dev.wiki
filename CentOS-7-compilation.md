## Preparation

In case of minimal distribution installation
```bash
sudo yum group install 'Development tools'
```

If you want to compile with libdb4 you need to install EPEL repository.
```bash
sudo yum install epel-release
sudo yum install libdb4 libdb4-cxx libdb4-cxx-devel
```

```bash
sudo yum install libevent-devel libtool-ltdl-devel
```
## Compilation
In order to build current version use

```bash
./autogen.sh
./configure --disable-tests
make
```