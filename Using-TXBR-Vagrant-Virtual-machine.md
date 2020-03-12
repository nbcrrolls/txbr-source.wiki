[vagrant]: https://www.vagrantup.com/
[virtualbox]: https://www.virtualbox.org/wiki/Downloads?replytocom=98578

This page describes how to startup and use the Vagrant virtual machine definition included in the txbr-source source tree.

### Requirements

* [Vagrant][vagrant]
* [Virtualbox][virtualbox]

### Step 1

Clone the txbr-source tree

```Bash
git clone https://github.com/nbcrrolls/txbr-source.git
# or download source tree from https://github.com/nbcrrolls/txbr-source/releases
```

### Step 2  Start up Vagrant virtual machine

```Bash
cd txbr-source/vagrant
vagrant up
```
**NOTE:** **vagrant up** can take 5 to 10 minutes to create and configure the virtual machine

### Step 3 Getting **TXBR** onto Vagrant VM

First connect to the vagrant virtual machine:

```Bash
vagrant ssh -- -X
cd /home/vagrant
git clone https://github.com/nbcrrolls/txbr-source.git
``` 

### Step 4 Build & Install txbr

```Bash
# assuming connected to vm from step 3 and already within txbr-source directory
cd /home/vagrant/txbr-source
. /etc/profile.d/modules.sh
module load mpi/openmpi-x86_64
export LD_LIBRARY_PATH=/lib64:/usr/lib64/mpich/lib:/usr/local/IMOD/lib:/usr/local/IMOD/qtlib
python setup.py build
sudo python setup.py install
```

**NOTE:** The three lines above `. /etc/profile.d/modules, module load.., and export LD_LIBRARY_PATH` need to be run (or ideally added to .bashrc or .bash_profile) if one wants to run txbr in another terminal

### Step 6 Reconstruct flockhouse virus in example directory

```Bash
cd examples/data
tar -zxf fhv6.tar.gz
cd fhv6
runtxbr.py -b fhv6a,fhv6b
```

