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
Making changes is easy: open `your_file_name.sex` in your favorite text editor and adjust `value` next to the relevant keywords. Check the documentation for a full list of SExtractor keywords. Below are some keywords and their descriptions to get you started: