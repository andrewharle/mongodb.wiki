This is the wiki for documenting the build of a debian package for mongodb on armhf architecture.

In the master branch the 'dirty' (patched) source is stored. This is useful because it shows the source as it will be built from the src+debian quilt patches (`dpkg-source --commit`). It can be cleaned using `dh clean`. 

# Build environment

https://packages.debian.org/bullseye/sbuild-debian-developer-setup

https://wiki.debian.org/sbuild