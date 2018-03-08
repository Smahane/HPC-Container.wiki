### What is Singularity Hub?

Singularity Hub is a registry for scientific [linux container](https://opensource.com/resources/what-are-linux-containers).

### How does it work?

You can follow some basic steps to build your scientific containers.

1. create an account on Singularity Hub, authentication is with Github
2. connect a Github repository to a new container collection. This means creating a webhook that will trigger a new build at each push to the repository. One collection coincides with one repository, and holds multiple images.
3. push the Singularity build recipe (a text file specification to build your image called Singularity) to the repository to trigger the build

* Singularity-Hub will be notified of the push via the webhook, and the build recipe file will be version controlled via the Github commit. This repo url, commit id, storage location, and some secrets are then sent to Singularity Hub builders.

* the container is built on the cloud, and when finished, is accessible programatically from the Singularity command line client, or the Singularity Global client.