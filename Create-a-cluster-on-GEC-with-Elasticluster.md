For more information, visit: https://github.com/gc3-uzh-ch/elasticluster 

#### PS: Elasticluster can't ssh to any external IP from the ORTCE machines due to SOCKS5 proxy running on our lab. Please use other environments like GCE with no SOCKS/firewall issue to deploy your cluster.

1. Installation system:
* Start a tiny VM on GCE
* Connect to this tiny VM via SSH and install ElastiCluster there (see bellow)
* Follow the steps bellow and use the tiny VM to deploy the cluster 

2. Create a conda environment and install dependencies:

         $ conda create -n elasticluster python=2.7
         $ source activate elasticluster
         $ conda install -c anaconda openssl libffi 
 

3. Download and install elasticluster:

         #Set proxy only if installing on ORTCE systems
         $ git config --global http.proxy http://proxy.jf.intel.com:911 
         $ git clone https://github.com/gc3-uzh-ch/elasticluster.git
         $ cd elasticluster/
         $ pip install --upgrade pip
         $ pip install -e .
         $ elasticluster list-templates             # Test the installation. 
 
4. Configure [gcloud](https://cloud.google.com/sdk/gcloud/) (if that's what you use)

         $ gcloud init

5. Configure Elasticluster
Edit the ~/.elasticluster/config file as appropriate.  Here is an example of a working config file:
[elasticluster.config](https://github.intel.com/sdouyeb/Intel-on-the-Cloud/blob/master/elasticluster.config)

 Here are some more examples: http://gc3-uzh-ch.github.io/elasticluster/

#### PS:  It is recommended to create a costume image then use it to create your cluster by providing its link in the ~/.elasticluster.config. For example:

    image_id=https://www.googleapis.com/compute/v1/projects/hpc-test-182520/global/images/image-gold

### Usage: 
* Start slurm cluster with the name `mycluster`

        $ elasticluster start redhatslurmcluster -n mycluster
 

* SSH to the frontend node:

        $ elasticluster ssh mycluster`

* Upload files for the front node:

          $ elasticluster sftp mycluster
          $ put $files
### Success!
I have now a 4 node cluster with a head node that are all configured to ssh between each other and have the home directory shared between them. All the files copied to the head node (mycluster) should be available in all the cluster nodes.