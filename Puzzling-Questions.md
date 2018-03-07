### How to copy files to Singularity Hub?

There is no access to the host from within %post. The only way to get files in there is via a network, meaning wget / git / curl. Generally, if the files you need to copy are too big to host in the repository, then you need to put them in a web accessible place and use standard wget or curl in the %post section.