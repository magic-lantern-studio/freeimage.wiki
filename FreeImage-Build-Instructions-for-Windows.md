This page describes how to build FreeImage for the Linux platform.

# Download the Source

~~~~~
git clone --branch magiclantern git@github.com:magic-lantern-studio/freeimage.git freeimage
~~~~~

The source tree will be cloned into the **freeimage** directory. Also, the branch will be set to _magiclantern_, bringing in all the modifications made to support the Magic Lantern projects.

# Build and Install the Source

To build FreeImage for the Windows 11 platform, use the **FreeImage.vs2022.sln** Microsoft Solution. This solution is for Visual Studio 2022.
Upon success, the Release and Debug versions of the library will be found in the **Dist** directory.

>[!Note]
> Set the **FREEMIMAGEDI** environment variable to this **Dist** directory.