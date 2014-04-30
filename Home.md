# Swiss Ephemeris for .Net

This project is an Astrodienst Swiss Ephemeris (http://www.astro.com/swisseph/) .Net portage from C to C# in a PCL project for cross platform usage.

# Firsts steps

Our first step is to convert the C source code to C#, and provide some conversions from C like string format.

[[C code conversion|c-code-conversion]].

# Seconds steps

When we got a correct C conversion, we rewrite public methods to use a more .Net/C# friendly code. Using classes and structs
instead of array of double, returns values instead of reference parameters, throw exception instead of reference 'serr', etc.

For this we create more classes to manage each domain (date, math, etc.) and the Sweph class federate all this classes.

The 'Swisseph' inherits from 'Sweph', and we replace each 'swe_*' methods by equivalent in 'Sweph'.


# References

The Swiss Ephemeris Programming Interface documentation : http://www.astro.com/swisseph/swephprg.htm.

Last code source of Swiss Ephemeris from ftp://ftp.astro.ch/pub/swisseph/.

The NASA JPL resouces : http://www.jpl.nasa.gov/, http://ssd.jpl.nasa.gov/.

Minor planet names : <http://www.minorplanetcenter.net/iau/lists/MPNames.html>.