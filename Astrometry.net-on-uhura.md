### Path

The executable for astrometry.net is called ``solve-field`` and is currently not in your default path.  It is located at
```
/usr/local/astrometry/bin/solve-field
```

You can include the path to it into your start-up scripts by adding the line
```
export PATH=${PATH}:/usr/local/astrometry/bin
```
to your ``.bash_profile`` file.

### Running ``solve-field''

The full instructions are available at [http://astrometry.net/doc/readme.html](http://astrometry.net/doc/readme.html).  To solve the astrometry of a field with approximate knowledge of the center coordinates, run
```
solve-field --ra [raguess] --dec [decguess] --radius [searchrad] [filename]
```
and replacing ``[raguess]`` etc. with your estimates of the center position.  The search radius is specified in degrees.

### Looping over many files

To solve the astrometry of multiple images, you can loop over them with a simple bash script.  Here is an example:
```
#! /bin/bash -u

filename = $1

while read filename
do
   solve-field --ra [arguments] ${file}  # complete this line with your call to solve-field
done < filelist
```
Copy these lines into a text file that will be your script, e.g.  ``wcs_script.sh``, and edit it accordingly (you need to replace ``[arguments]`` with your call to ``solve-field``).  Make the script executable by running 
```chmod 755 wcs_script.sh```
Run the script as
```
.wcs_script.sh [filename]
```
where ``[filename]`` needs to be replaced with the name of a text file that lists the image you would like to solve.