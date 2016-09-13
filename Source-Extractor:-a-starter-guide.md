## Syntax
If you've forgotten the syntax for SExtractor, just type `sex` on the command line.  The following should appear on your screen:
```
            SExtractor  version 2.8.6 (2013-01-07)

by Emmanuel BERTIN <bertin@iap.fr>
visit http://astromatic.iap.fr/software/sextractor
    
> SYNTAX: sex <image> [<image2>][-c <configuration_file>][-<keyword> <value>]
> to dump a default configuration file:          sex -d
> to dump a default extended configuration file: sex -dd
> to dump a full list of measurement parameters: sex -dp
```

SExtractor takes an input image (.fits file) and will return a catalog with output information of your choosing. To adjust the software settings, you will need to make a configuration file. You can also specify settings directly on the command line using keywords.  These will override the corresponding settings in the configuration file.

##The Configuration File
To create the default configuration file, type `sex -d > your_file_name.sex`

The configuration file is written in the following format:
```
KEYWORD    value          #comment
```
Making changes is easy: open `your_file_name.sex` in your favorite text editor and adjust `value` next to the relevant keywords. Check the documentation for a full list of SExtractor keywords. Below are some keywords you should change to get started:

**CATALOG_NAME**   the default is `test.cat`. Change this to something meaningful (make sure you have a naming convention so you don't drown in a sea of mystery files later on)

**CATALOG_TYPE**   set to `ascii`

**PARAMETERS_NAME** this file tells SExtractor what to put into the catalog. If default.param is not in your current directory, you will have to either move it there or change the value to `/path/to/default.param` . See below for more information on the parameter file

**FILTER_NAME**     again, if default.conv is not in your current directory, move it there or change the value to `/path/to/default.conv`

**GAIN** conversion factor from electrons to ADU. you need to set this so your uncertainties are correct. (why?)

**STARNNW_NAME**	set value to `/path/to/default.nnw`

##Keywords on the Command Line
You may specify any of the configuration file keywords on the command line as in the following example:
```
sex image_04.fits -c your_config_file.sex -CATALOG_NAME image_04.cat -CATALOG_TYPE ascii
```
If a keyword appears both on the command line and in the configuration file, SExtractor will use the command line value.  

##The Parameter File

To create a parameter file containing all possible parameters, type `sex -dp > some_filename.param`. Open the .param file in a text editor and remove the comments `#` preceeding the parameters you want your catalog to contain.  Make sure that you set the keyword **PARAMETERS_NAME** to the path of your new .param file. 