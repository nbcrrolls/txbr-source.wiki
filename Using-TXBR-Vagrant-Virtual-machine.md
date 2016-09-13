This page describes how to startup and use the Vagrant virtual machine definition included in the txbr-source source tree.

### Step 1

Clone the txbr-source tree

```Bash
git clone https://github.com/nbcrrolls/txbr-source.git
```

### Step 2  Start up Vagrant virtual machine

```Bash
cd txbr-source/vagrant
vagrant up
```
**NOTE:** **vagrant up** can take 5 to 10 minutes to create and configure the virtual machine

### Step 3 Download copy of **TXBR** zip file

In this step download a copy of the txbr source tree as a zip file from:

https://github.com/nbcrrolls/txbr-source

![Download txbr source from github](images/download_source.png)

Then copy or move it to **vagrant/** directory under current source tree.  Below is a command to do this if currently residing in **txbr-source** directory and on a Linux box:

```Bash
mv Downloads/txbr-source-master.zip vagrant/.
```

### Step 4 Connect to Vagrant virtual machine

```Bash
vagrant ssh -- -X
``` 

### Step 5 Build & Install txbr
```Bash
# assuming connected to vm from step 3
cp /vagrant/txbr-source-master.zip .
unzip txbr-source-master
cd txbr-source-master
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

