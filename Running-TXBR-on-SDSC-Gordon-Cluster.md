This page contains instructions on running TXBR on SDSC Gordon cluster using the txbr singularity image.


# Step 1 Building singularity image

```Bash
git clone https://github.com/nbcrrolls/txbr-source
make singularity
```

# Step 2 Copy singularity image to Gordon

```Bash
scp dist/<TXBR img file> gordon.sdsc.edu:/oasis/scratch/<REPLACE WITH GORDON USERNAME>/temp_project

# also copy up fhv6
scp examples/data/fhv6.tar.gz /oasis/scratch/<REPLACE WITH GORDON USERNAME>/temp_project
```

# Step 3 Start interactive job on gordon

```Bash
ssh gordon.sdsc.edu
qsub -I -q normal -l nodes=1:ppn=16:native,walltime=2:00:00 -A <ENTER PROJECT>
```

# Step 4 Run txbr on fhv6 NOT WORKING

```Bash
cd /oasis/scratch/<REPLACE WITH GORDON USERNAME>/temp_project
tar -zxf fhv6
cd fhv6
/opt/singularity/bin/singularity run ../<TXBR img file>

```

When done type **exit** to get off of compute node