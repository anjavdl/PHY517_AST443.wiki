## Purpose
SExtractor takes an input image (.fits file) and returns a catalog with various object properties (position, flux, and many more).  

## Syntax
SExtractor is run via the command `sex` on the command line.  Just typing `sex` should bring up this helpfile:
```
            SExtractor  version 2.8.6 (2013-01-07)

by Emmanuel BERTIN <bertin@iap.fr>
visit http://astromatic.iap.fr/software/sextractor
    
> SYNTAX: sex <image> [<image2>][-c <configuration_file>][-<keyword> <value>]
> to dump a default configuration file:          sex -d
> to dump a default extended configuration file: sex -dd
> to dump a full list of measurement parameters: sex -dp
```

To adjust the software settings, you will need to make a configuration file. You can also specify settings directly on the command line using keywords.  These will override the corresponding settings in the configuration file.

## Set-up

Copy the following files to your directory:  
https://github.com/anjavdl/PHY517_AST443_Fall2016/blob/master/exoplanet/default.se  
https://github.com/anjavdl/PHY517_AST443_Fall2016/blob/master/exoplanet/default.param  
These are your default configuration and default parameter files, respectively.

##The Configuration File

The configuration file is written in the following format:
```
KEYWORD    value          #comment
```
Making changes is easy: open `default.se` in your favorite text editor and adjust `value` next to the relevant keywords. Check the documentation for a full list of SExtractor keywords. Below are some keywords you should change to get started:

**CATALOG_NAME**   the default is `test.cat`. Change this to something meaningful (make sure you have a naming convention so you don't drown in a sea of mystery files later on)

**PARAMETERS_NAME** this file tells SExtractor what to put into the catalog. See below for more information on the parameter file.

## Running Sextractor and specifying keywords on the Command Line
You may specify any of the configuration file keywords on the command line as in the following example:
```
sex image_04.fits -c default.se -CATALOG_NAME image_04.cat
```
If a keyword appears both on the command line and in the configuration file, SExtractor will use the last instance.  

##The Parameter File

The parameter file specifies which object attributes SExtractor returns for every detected object.  The default file above is only a small subset of the available keywords; you can see a full list by typing `sex -dp`. Note that `#` at the beginning of a line means the parameter is commented out and is not returned.  
If you write your own parameter file, make sure that you set the keyword **PARAMETERS_NAME** to the path of your new .param file. 

## More information

SExtractor's webpage at Astromatic (includes the official manual):  
http://www.astromatic.net/software/sextractor  
SExtractor forum:  
http://www.astromatic.net/forum/forumdisplay.php?fid=4  
"SExtractor for Dummies":  
http://mensa.ast.uct.ac.za/~holwerda/SE/Manual_files/Guide2source_extractor.pdf