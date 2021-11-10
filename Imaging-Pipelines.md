## Getting a Measurement Set

First create a measurement set from the TART telescope. This is done using the tart2ms package:

    sudo pip3 install tart2ms --upgrade

Then download a set

    tart2ms --ms tart.ms

## Using wsclean

This will make a basic image that doesn't really do clean at all. Its pretty awful really. 

    wsclean -v -scale 0.1 -size 1750 1750  -make-psf  -pol RR tart.ms

## Using disko

