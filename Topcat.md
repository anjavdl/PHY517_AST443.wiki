Topcat can interact with ds9.  Given a catalog of objects with sky coordinates (or pixel positions x,y), you can "send" your table (or a subset that you selected) to be overlaid onto ds9.

1. Open your image in ds9.
2. Start up topcat from the same terminal, and open your catalog.
3. In ds9, click on File -> SAMP -> Connect .
4. In topcat, click on File -> Send table to -> SAOImage ds9 .
5. This will bring the ds9 catalog tool.  If necessary, specify the correct coordinate columns and system (wcs vs. image).

