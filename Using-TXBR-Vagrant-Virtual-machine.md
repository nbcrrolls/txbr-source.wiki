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

There are three options here. Option **1** is to download txbr from github on the host computer and copy over to Vagrant. Option **2** is to copy the txbr source tree into **vagrant** folder so the VM can see it. Option **3** (documented below) is to directly clone txbr from github on the vm.

#### Option 3

First connect to the vagrant virtual machine:

```Bash
vagrant ssh -- -X
``` 

#### Option 2

First download a copy of the txbr source tree as a zip file from:

https://github.com/nbcrrolls/txbr-source

By clicking on the **Clone or download** button circled in red below. Then click on **Download ZIP** button at bottom of popup that appears, circled in green below.

![Download txbr source from github](images/download_source.png)

Now copy or move the downloaded **zip** file to **vagrant/** directory under current source tree.  
Below is a command to do this if the terminal is currently residing in **txbr-source** directory and on a Linux box:

```Bash
mv Downloads/txbr-source-master.zip vagrant/.
```

### Step 4 Connect to Vagrant virtual machine

If not already connected from above.

```Bash
vagrant ssh -- -X
``` 

### Step 5 Build & Install txbr
```Bash
# assuming connected to vm from step 3 and already within txbr-source directory
. /etc/profile.d/modules.sh
module load mpi/openmpi-x86_64
export LD_LIBRARY_PATH=/lib64:/usr/lib64/mpich/lib:/usr/local/IMOD/lib:/usr/local/IMOD/qtlib
python setup.py build
sudo python setup.py install
```

### Step 6 Reconstruct flockhouse virus in example directory

```Bash
cd examples/data
tar -zxf fhv6.tar.gz
cd fhv6
runtxbr.py -b fhv6a,fhv6b
```

