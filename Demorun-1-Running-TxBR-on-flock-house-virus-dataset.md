[mrc]: http://bio3d.colorado.edu/imod/doc/mrc_format.txt
[m5]: https://aws.amazon.com/ec2/instance-types/m5/
[howto]: https://confluence.crbs.ucsd.edu/pages/viewpage.action?pageId=13042123

## Reconstruction of flock house virus via TxBR

These steps below perform reconstruction of flock house virus dataset that is part of the TxBR distribution.

This animation below shows the input data (2 collections with 60 tilts each) along with green circles that track the beads used for reconstruction.

![A movie showing input data for flock house virus](images/fhv6preali.gif)


### Step 1) Connect via ssh to instance created by these [instructions](Launching-TxBR-via-AWS-CloudFormation)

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

**NOTE:** [Click here for more information on TxBR][howto]

```Bash
runtxbr.py -b fhv6a,fhv6b
```

Output:

```Bash
INFO: txbr_align.py -b fhv6a,fhv6b -d /home/centos/txbr-source-3.1.2rc6/examples/data/fhv6 --wd /home/centos/txbr-source-3.1.2rc6/examples/data/fhv6 --bin 1
INFO: Load project: (b='fhv6a,fhv6b',d='/home/centos/txbr-source-3.1.2rc6/examples/data/fhv6',bin='1')
INFO: Initialize TxBR project: (/home/centos/txbr-source-3.1.2rc6/examples/data/fhv6,fhv6) ['a', 'b']
INFO: Project bin factor set to: 1
INFO: Load Reconstruction from /home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/fhv6.txbr
INFO: Reconstruction loaded for series /home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/fhv6.txbr...
INFO: Load series: (b='fhv6a',d='/home/centos/txbr-source-3.1.2rc6/examples/data/fhv6',bin='1')
INFO: Set the bin factor of txbr.utilities.datastack.MRCStack: /home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/fhv6a.preali, bin=1 to 1
INFO: Load tilt angles for series <txbr.txbr.TxBRSerie: basename='fhv6a', dir='/home/centos/txbr-source-3.1.2rc6/examples/data/fhv6', wd='/home/centos/txbr-source-3.1.2rc6/examples/data/fhv6'>.
INFO: 63 tilt angles loaded for fhv6a... from its stack
INFO: Loading map from /home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/fhv6a.txbr.bin1.
INFO: Projection Map loaded for /home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/fhv6a.txbr.bin1...
INFO: Loading map from /home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/fhv6a.trj.
WARNING: Unable to load maps from /home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/fhv6a.trj!
INFO: Validate the series <txbr.txbr.TxBRSerie: basename='fhv6a', dir='/home/centos/txbr-source-3.1.2rc6/examples/data/fhv6', wd='/home/centos/txbr-source-3.1.2rc6/examples/data/fhv6'> against its metadata
INFO: (stack<->metadata)  sx: 1.00<->1.00    sy: 1.00<->1.00
INFO: Rescale series fhv6a to reconstruction <txbr.txbr.Reconstruction: fhv6 x:[-16.0,404.0] y:[-19.0,402.0] z:[-50.0,51.0]  scale:[1.0,1.0,1.0]>
INFO: Validate the series <txbr.txbr.TxBRSerie: basename='fhv6a', dir='/home/centos/txbr-source-3.1.2rc6/examples/data/fhv6', wd='/home/centos/txbr-source-3.1.2rc6/examples/data/fhv6'> against its metadata
INFO: (stack<->metadata)  sx: 1.00<->1.00    sy: 1.00<->1.00
INFO: Series 'fhv6a' has been added
INFO: Load series: (b='fhv6b',d='/home/centos/txbr-source-3.1.2rc6/examples/data/fhv6',bin='1')
INFO: Set the bin factor of txbr.utilities.datastack.MRCStack: /home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/fhv6b.preali, bin=1 to 1
.
.
.
.
[/home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/txbr-backprojection/bin1/fhv6_z_-50.0.out] /home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/txbr-backprojection/bin1/fhv6_z_-50.00.out 99
[/home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/txbr-backprojection/bin1/fhv6_z_-50.0.out] /home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/txbr-backprojection/bin1/fhv6_z_-50.00.out 100
[/home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/txbr-backprojection/bin1/fhv6_z_-50.0.out] /home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/txbr-backprojection/bin1/fhv6_z_-50.00.out 101
INFO: imod /home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/txbr-backprojection/bin1/fhv6_z_-50.0.out /home/centos/txbr-source-3.1.2rc6/examples/data/fhv6/txbr-align/bin1/fhv6.mod
INFO: Total Time for the backprojection: 20.446744
3dmod: cannot connect to X server 
```

Final results are stored in **txbr-backprojection/bin1/fhv6_z_-50.0.out** which is an [MRC][mrc] file. The animation below shows the reconstruction.

![A movie reconstruction for flock house virus](images/fhv6_reconstruction.gif)






