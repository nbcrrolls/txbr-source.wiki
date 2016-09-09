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