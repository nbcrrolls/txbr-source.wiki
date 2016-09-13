This page describes how to startup and use the Vagrant virtual machine definition included in the txbr-source source tree.

### Step 1

Clone the txbr-source tree

```Bash
git clone https://github.com/nbcrrolls/txbr-source.git
```

### Step 2  Start up Vagrant virtual machine

```Bash
cd txbr-source/vagrant
./start_vm.sh
```

### Step 3 Connect to Vagrant virtual machine

```Bash
vagrant ssh -- -X
``` 

### Step 3 Build & Install copy of txbr copied by **start_vm.sh**

```Bash
# assuming connected to vm from step 3
cd /vagrant/txbr
python setup.py build
sudo python setup.py install
```

**NOTE:** Instead of running **Step 3** one could also invoke **git clone** to download txbr-source into virtual machine and build that. If this is done, be sure to update **setup.cfg** in the txbr-source directory.