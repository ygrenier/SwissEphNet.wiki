# Loading files

SwissEphNet is a Portable Classe Library and we don't have file access.

As Swiss Ephemeris use some data files, an event exists for loading the files required.

```C#
using (var sweph = new SwissEphNet.SwissEph()) {
    sweph.OnLoadFile += (s, e) => {
        // Loading file
    };
    // Use it
}
```

The ```LoadFileEventArgs``` contains :
* ```FileName``` : Full name of the file required.
* ```File``` : A ```System.IO.Stream``` object of the file.

If the file not exists leave ```LoadFileEventArgs.FileName``` as ```null```.

## Search paths

By default the search paths is "[ephe]", so you can detect the default search by this name.

If you define the ephemeris path with ```SwissEphNet.SwissEph.swe_set_ephe_path()``` the search works like the original Swiss Ephemeris (http://www.astro.com/swisseph/swephprg.htm#_Toc379890481).


