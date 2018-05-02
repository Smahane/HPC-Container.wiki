## Goals: 
Create an automated solution to evaluate benchmarking efforts on Endeavor, ORTCE and other compute environments through HPC containers. This reduces the overhead of AEs to manually run benchmarks every time there is a new request.

## Desired result:
- Create a container that includes the binary(s), run and parse scripts for running single and cluster nodes
- Create a container that runs for best performance on SKL and KNL (ideally auto detect the architecture, or a separate container for each architecture)
- Create it with a definition file that is easy to modify/maintain 

## General rules:

- The container must build, run, and parse the resutls
- Avoid any hard-codded values as much as you can. For example:

        use: 
      $ source /opt/intel/bin/compilervars.sh intel64
        Instead of
      $ source /opt/intel/compilers_and_libraries_2018.2.199/linux/bin/compilervars.sh intel64
- Create an "easy to read" definition file. Remember, it will be used by others!
- Avoid complicated scripts and hard to understand flow to facilitate maintenance
- Test your image and make sure everything works as expected


## Optional Readings:
- [What are containers and why do you need them?](https://www.cio.com/article/2924995/software/what-are-containers-and-why-do-you-need-them.html)
- [Singularity](http://singularity.lbl.gov/)
- [Docker vs Singularity vs Shifter in an HPC environment](http://geekyap.blogspot.com/2016/11/docker-vs-singularity-vs-shifter-in-hpc.html)

# Instructions to create a Singularity container on ORTCE lab:

## Build host system requirement:

To build a container, you need a host with the following:

- Sudo permission
- Singularity installed in the OS


## Build the container
1. Create a [definition file](http://singularity.lbl.gov/docs-recipes). See a working example of [Singularity.lammps](https://github.com/Smahane/HPC-Container/blob/master/Singularity.lammps)
2. Create an empty singularity image:


> PS: Please follow this naming convention of the container: $appname.$compilerVersion.simg 

        $ singularity image.create --size 4056 lammps.18-0-2.simg

3. Build the image as a sudo:
    
        $ sudo singularity build --writable lammps.18-0-2.simg Singularity.lammps

4. You can change and build a section at the time. Example of building %setup section only:

        $  sudo singularity build --writable --section setup lammps.18-0-2.simg Singularity.lammps

## Run the container (Test it)

 * In Detached mode:
       
          $ ./lammps.18-0-2.simg $NUMCORES

 * With the [exec](http://singularity.lbl.gov/docs-exec) command:

          $ source /opt/intel/psxe_runtime/linux/bin/compilervars.sh intel64
          $ mpirun -np 40 singularity exec lammps.18-0-2.simg /lammps/lmp_intel_cpu_intelmpi -in /lammps/in.intel.airebo -log none -pk intel 0 omp 2 -sf intel -v m 0.2 -screen /tmp/in.intel.lj.log

## More examples:
 * [Gromacs](https://github.com/intel/Intel-HPC-Container/tree/master/containers/gromacs)

 *  [NAMD](https://github.com/intel/Intel-HPC-Container/tree/master/containers/namd)
## Tips:
 * You must be root on the host you are building your container on
 * Singularity must be installed on the OS not in a shared drive in order for it to work
 * When building the container, you are a "sudo". This means, your container won't have access to your /nfs/../<username> location
 * If you make changes to the definition file, you must build the container or the section modified in order to apply the changes to the container. 

## Access to this project:

If you would like to see all the containers in the automation suite:

* Create an account in the https://github.intel.com/
* Search for "Intel-HPC-Container" project 