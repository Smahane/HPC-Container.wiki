* Create an empty Singularity Container Image

  `$ sudo singularity create –-size 2048 milc.img` 
 
* Create a definition file for your image

Create Singularity config file  to custom build your container. This file should include all the dependencies that your application will need to run. Also, the binaries, workloads, env variables and any input files needed (For more details, see http://singularity.lbl.gov/docs-recipes ).

This is a working example of a config file for MILC. The %setup, %post and %runscript should have all what needed for MILC to run:

  [milc_centos.conf](https://github.intel.com/sdouyeb/Intel-on-the-Cloud/blob/master/milc_centos.conf)

* Build the MILC container using the definition file above:

    `$sudo singularity build milc.img milc_centos.conf`

If you get an error and need to modify the config file, you need to rebuild the container with the --force arg:

     `$sudo singularity build --force milc.img centos.conf`
 

* Run the container on the system it was built on as a test as:

    `$singularity run milc.img `
     `OR`
    `$./milc.img`
* Copy your container to the cloud instance

     `$ gcloud compute scp milc.img $username@instance-name:~/ `
 

* Run your container in the instance. You must have Singularity installed on the cloud system to be able to run.

    `$ gcloud compute ssh $username@instance-name.`
    `$./milc.img`