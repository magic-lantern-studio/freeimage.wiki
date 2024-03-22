This page describes how to build FreeImage for the Linux platform.

# Download the Source

~~~~~
git clone --branch magiclantern git@github.com:magic-lantern-studio/freeimage.git freeimage
~~~~~

The source tree will be cloned into the _freeimage_ directory. Also, the branch will be set to _magiclantern_, bringing in all the modifications made to support the Magic Lantern projects.

# Build and Install the Source

To install FreeImage, follow the instructions in the README.linux file distributed with the FreeImage package. Essentially, the instructions are:

~~~~~
cd freeimage
make
sudo make install
~~~~~

This will install FreeImage into _/usr/lib_ with accompanying headers files located in _/usr/include_.

Note that on Linux, the FREEIMAGEDIR environment variable is not currently being used by the Magic Lantern build system.

Note that FreeImage v3.18.0 is required for Ubuntu 18.04 platform (earlier versions fail to build).