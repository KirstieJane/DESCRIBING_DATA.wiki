### Required Installations

1. [Freesurfer](https://surfer.nmr.mgh.harvard.edu/fswiki/DownloadAndInstall)
2. [anaconda](http://continuum.io/downloads#all)
3. [VTK](http://www.vtk.org/VTK/resources/software.html#latestcand) by typing ```conda install vtk```
4. [Mayavi](http://mayavi.sourceforge.net/install.html) by typing ```conda install mayavi```
5. [Nibabel](http://nipy.sourceforge.net/nibabel/installation.html#installation) by typing ```pip install nibabel```
6. [pysurfer](http://pysurfer.github.io/install.html) by typing ```pip install pysurfer```

Please note - if you try to google how to install either VTK or mayavi you will end up in a world of pain! Anaconda will be your friend...I hope!

### Getting Kirstie's code

Download the latest release from https://github.com/HappyPenguin/DESCRIBING_DATA/releases.

Unzip into a location of your choice and use the command `chmod +x */*.py` to ensure you can execute the commands.

### Plotting parcellation values for the NSPN (area=500) parcellation

This uses the ```pysurfer_plot_parcellation_surface_values.py``` command.

You can find the help information by typing:
```pysurfer_plot_parcellation_surface_values.py --help```

Which will return:

    usage: pysurfer_parcellation.py [-h] [--fsaverageid fsaverage_id]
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

```pysurfer_plot_parcellation_surface_values.py -u 1 -c hsv -t -98 -s pial --center `pwd` temp_testing.txt```

Document where the PNGs are saved.

http://matplotlib.org/examples/color/colormaps_reference.html

### Viewing the pictures you've made

```gthumb *png```

