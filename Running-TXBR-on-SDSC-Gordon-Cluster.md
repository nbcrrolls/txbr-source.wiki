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

## ERROR on Gordon, need to fix:

```Bash
/opt/singularity/bin/singularity run txbr-v3.1.2-dev.img 
WARNING: Non existant 'bind point' in container: '/projects'
WARNING: Non existant 'bind point' in container: '/oasis'
Traceback (most recent call last):
  File "/usr/bin/runtxbr.py", line 7, in <module>
    import util
  File "/usr/lib64/python2.7/site-packages/util/__init__.py", line 12, in <module>
    from improcess import *
  File "/usr/lib64/python2.7/site-packages/util/improcess.py", line 3, in <module>
    import pylab
  File "/usr/lib64/python2.7/site-packages/pylab.py", line 1, in <module>
    from matplotlib.pylab import *
  File "/usr/lib64/python2.7/site-packages/matplotlib/pylab.py", line 265, in <module>
    from matplotlib.pyplot import *
  File "/usr/lib64/python2.7/site-packages/matplotlib/pyplot.py", line 97, in <module>
    _backend_mod, new_figure_manager, draw_if_interactive, _show = pylab_setup()
  File "/usr/lib64/python2.7/site-packages/matplotlib/backends/__init__.py", line 25, in pylab_setup
    globals(),locals(),[backend_name])
  File "/usr/lib64/python2.7/site-packages/matplotlib/backends/backend_gtkagg.py", line 10, in <module>
    from matplotlib.backends.backend_gtk import gtk, FigureManagerGTK, FigureCanvasGTK,\
  File "/usr/lib64/python2.7/site-packages/matplotlib/backends/backend_gtk.py", line 13, in <module>
    import gtk; gdk = gtk.gdk
  File "/usr/lib64/python2.7/site-packages/gtk-2.0/gtk/__init__.py", line 64, in <module>
    _init()
  File "/usr/lib64/python2.7/site-packages/gtk-2.0/gtk/__init__.py", line 52, in _init
    _gtk.init_check()
RuntimeError: could not open display
[churas@gcn-20-68 temp_project]$ /opt/singularity/bin/singularity run txbr-v3.1.
```

When done type **exit** to get off of compute node