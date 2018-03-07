For more information, visit [http://singularity.lbl.gov/docs-recipes](http://singularity.lbl.gov/docs-recipes)

To build a single container with two or more different apps, you need to use a context of internal modules called apps based on the [Standard Container Integration Format](http://containers-ftw.org/SCI-F/)

Here is a working config file that contains both MILC and HACC apps in a single container. Readability of the config file is very important.
           [apps.conf](https://github.intel.com/sdouyeb/Intel-on-the-Cloud/blob/master/apps.conf)

###  Example usages:
 * Create and build the container:

       $  sudo singularity create –-size 2048 apps.img
       $  sudo singularity build apps.img apps.conf`

* Container help message:

       $  singularity help apps.img

* What apps are installed?

        $  singularity apps tceApps.img
        $  milc
        $  hacc

* Ask for help for a specific app!

       $  singularity help --app milc tceApps.img
       $  This is a container to run MILC binarie on SKL machine. just type singularity run milc.img and should run
	
Run a particular app

       $  singularity run --app milc tceApps.img

Run all the apps in the container

       $  singularity run tceApps.img

singularity inspect --app milc tceApps.img 

       $  {
       $  	"SINGULARITY_APP_NAME": "milc",
       $  	"SINGULARITY_APP_SIZE": "1MB"
       $  }

