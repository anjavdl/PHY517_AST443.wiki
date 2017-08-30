## Official experiment description
[https://github.com/anjavdl/PHY517_AST443/blob/master/exoplanet/transit_planet_lab.pdf](https://github.com/anjavdl/PHY517_AST443/blob/master/exoplanet/transit_planet_lab.pdf)  
(Last update:  2016-09-11)

## Selecting your targets

1) Download the catalog of transiting exoplanets from  
[http://exoplanet.eu/catalog/all_fields/?f=%22transit%22+IN+detection](http://exoplanet.eu/catalog/all_fields/?f=%22transit%22+IN+detection)  
Note: topcat (see [Astro Software](https://github.com/anjavdl/PHY517_AST443/wiki/Astro-Software) page) is a nice tool for viewing the table.

2) The catalog does not tell you the dimming in magnitude, nor the duration of one transit.  You can calculate both from the table.  You also need to predict the transit times, as well as their duration (for the duration, it's ok to calculate an upper limit).  Predicting the transit times is not easily done in a table viewer like topcat.  Use your favorite programming language for this part.

3) Select suitable stars / transits:
- Use the RA and Dec coordinates to select stars that are observable from Stony Brook in September.  
- Select stars that are bright (the guideline suggests V<12.5, but the brighter, the better!) with a relatively large transit signature (more than 0.008 mag). 
-  What is a simple way to select only night-time transits from their Julian Date?

In this process, you can choose very stringent cuts that yield lists of only a few transits, which you can check manually on StarAlt (http://catserver.ing.iac.es/staralt/index.php).  Alternatively, you can choose looser cuts to see more candidate transits.  It then is helpful to convert (Ra, Dec, JD) to (azimuth, altitude, UTC), for which you can use [this python script](https://github.com/anjavdl/PHY517_AST443/blob/master/exoplanet/rdj2aau.py).
To use the script, prepare a text file with all your candidate events (each row should be one transit, i.e. one set of RA, Dec, JD, separated by a whitespace).  Run it as ``python rdj2aau.py in.txt out.txt``.

4) Choose 3 transits, staggering them out in the timeframe Sept. 6 - Oct. 6.  The latter two dates are your back-up dates in case the observations on the first night fail due to weather or technical problems.  Note that the transits can be for different stars / planets.

5) Send me your choice of dates - first come, first serve.  Include the results of your calculation for the mid-transit time, the transit duration, and the magnitude dip.  When should you arrive at the telescope?

6) Coordinate with the TAs to schedule Lab 0 **before** your first transit date.  Lab 0 can be done during the day-time, weather-independent.  Acquiring the data should take you less than 3 hours.