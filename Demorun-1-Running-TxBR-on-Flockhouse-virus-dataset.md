## Reconstruction of Flockhouse virus via TxBR

These steps below perform reconstruction of Flockhouse virus dataset that is part of the TxBR distribution.

### Step 1) Connect via ssh to instance created by these [instructions](yo)

```Bash
ssh centos@PublicDNS_VALUEFROM_WEBPAGE_ABOVE
```

### Quick and Dirty run

Here are the commands to run once logged into the instance. Below in Steps 2+ are more detailed instructions on what is happening. The commands below will take only a minute or two to run on an [m5][m5] instance.

```Bash
cd ~/txbr*/examples/data
tar -zxf fhv6.tar.gz
cd fhv6
runtxbr.py -b fhv6a,fhv6b
ls 
```

### Step 2) Run runtxbr.py

This step runs TxBR prediction on flockhouse virus. There are two tilts in this dataset (fhv6a & fhv6b) and must be specified on the command line as a comma delimited fashion with **-b** argument as seen below.

```Bash
runtxbr.py -b fhv6a,fhv6b
```

Output:


Final results are stored in **TODO**



