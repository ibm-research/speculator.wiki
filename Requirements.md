Speculator should easily work on any operating system recently updated. We
tested it mainly on Ubuntu 16.04 and Ubuntu 18.04.

At the moment the only hard requirement is `cmake 3.1`.

The following packages needs to be installed:

```
sudo apt install libjson-c-dev
sudo apt install libpfm4-deva  
sudo apt install ninja-build (optional)  
sudo apt install python-sqlalchemy  
sudo apt install cmake  
sudo apt install nasm  
```

Other two hard requirements for speculator to work properly are:

1) The system should be booted without **Secure Boot**

2) The `msr` kernel module should be loaded:

`sudo modprobe msr`


