Testing Using the GTZAN Dataset
-------------------------------

The GTZAN Genre Collection can be downloaded from here: http://marsyasweb.appspot.com/download/data_sets/

All of the data files are `.au` files, but our script expects `.wav` files. You can use [SoX](https://sourceforge.net/projects/sox/) to convert all files ending in `.au` in the current directory like so:

    for f in *.au; do sox -t au $f -t wav ${f%.au}.wav; done

This should give you a bunch of wav files which can be fed through the program.