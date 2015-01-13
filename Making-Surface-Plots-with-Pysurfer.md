### Required Installations

1. [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
2. [anaconda](http://continuum.io/downloads#all)
3. [VTK](http://www.vtk.org/VTK/resources/software.html#latestcand) by typing ```conda install vtk```
4. [Mayavi](http://mayavi.sourceforge.net/install.html) by typing ```conda install mayavi```
5. [Nibabel](http://nipy.sourceforge.net/nibabel/installation.html#installation) by typing ```pip install nibabel```
6. [pysurfer](http://pysurfer.github.io/install.html) by typing ```pip install pysurfer```

Please note - if you try to google how to install either VTK or mayavi you will end up in a world of pain! Anaconda will be your friend...I hope!

### Getting Kirstie's code

Download the [latest release](https://github.com/HappyPenguin/DESCRIBING_DATA/releases) of the DESCRIBING_DATA repository.

Unzip into a location of your choice and use the command `chmod +x */*.py` to ensure you can execute the commands.

You can either enter the whole (or relative) path to the command when you're running the code, or add the folder to your .bashrc file by appending:

    export PATH="<directory_containing_DESCRIBING_DATA_code>:$PATH"

for example:

    export PATH="/home/kw401/DRIVERS/:$PATH"

### Plotting parcellation values for the NSPN (area=500) parcellation

This uses the ```pysurfer_plot_500parcellation_surface_values.py``` command.

You can find the help information by typing:
```pysurfer_plot_500parcellation_surface_values.py --help```

Which will return:

    usage: pysurfer_plot_500parcellation_surface_values.py [-h] [--fsaverageid fsaverage_id]
                                    [-sd subjects_dir] [-c cmap] [--center]
                                    [-t thresh] [-l lowerthr] [-u upperthr]
                                    [-s surface]
                                    roi_file
    
    Plot values on a freesurfer surface
    
    positional arguments:
      roi_file              roi file containing list of measure values - one for
                            each region - csv format
    
    optional arguments:
      -h, --help            show this help message and exit
      --fsaverageid fsaverage_id
                            FSaverage subject id
      -sd subjects_dir, --subjects_dir subjects_dir
                            freesurfer subjects dir
      -c cmap, --cmap cmap  colormap
      --center              center the color bar around 0
      -t thresh, --thresh thresh
                            mask values below this value
      -l lowerthr, --lower lowerthr
                            lower limit for colorbar
      -u upperthr, --upper upperthr
                            upper limit for colorbar
      -s surface, --surface surface
                            surface - one of "pial", "inflated" or "both"

    Author: Kirstie Whitaker <kw401@cam.ac.uk>

An example command may look something like this:

```pysurfer_plot_500parcellation_surface_values.py -u 50 -c hsv -t -98 -s pial --center degree_values.txt```

Let's step through the different options:

**Positional arguments**
* The only positional argument is the `roi_file`.
    In the example above this is called `degree_values.txt`.
    The roi_file must contain must contain 308 values, one on each line and each corresponding to the 308 regions in the 500 parcellation. Do not put the names in this file, nor the index numbers, but do make sure not to mix them up!
    Note that a **positional argument** means you must have this file name come last.

* The first optional argument is `-h` or `--help`
* The plots will use a maximum value of 50 (`-u 50`). All regions that have a higher value than 50 will be set to 50.
* The values will be centered (`--center`) which means that 0 will be the center of the plot.
  * If the absolute value of the upper limit is larger than the absolute value of the lower limit the limits will be `-upper` to `+upper`. Otherwise they will be `-lower` to `lower`.
* The plots will be made on the pial surface (`-s pial`).
* The colors of each region will be given using the hsv color bar (`-c hsv`)
* Any values less than -98 will be masked out and appear grey on the plot (`-t -98`)
and they will range from the lowest value that is in the degree_values.txt file (rounded to the lowest 0.05) to an upper limit of 50 (.

the  
This command will take the file temp_testing.txt (which must contain 308 values, one on each line)

Document where the PNGs are saved.

http://matplotlib.org/examples/color/colormaps_reference.html

### Viewing the pictures you've made

```gthumb *png```

