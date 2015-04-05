## Introduction
This I find to be a very powerful and handy tool. It simply
plot a fits file and leave you in pan mode (matplotlib).

There exists some features if you need it envoked with different keywords.

## Keywords
* `-t`: Plot a telluric spectrum (only available from 1µm-2.5µm). This spectrum is from TAPAS.
* `-s`: Plot the Solar spectrum. This is from [BASS2000](http://bass2000.obspm.fr/home.php).
* `-m`: Plot a model (need to specify the PATH to the model). If `-m` and `-s` is specified, only the model will be plotted.
* `-l`: Plot vertival lines (multiple seperated with a space).
* `-r`: RV shift the spectrum (unit: km/s).
* `-r1`: RV shift the model/Sun (unit: km/s).
* `-r2`: RV shift the tellurics (unit: km/s).
* `-c`: Do a CCF for either
    1. `0`: nothing


has the feature to plot a part of the solar spectrum and telluric lines,
and finally redshift the spectrum.

For this script one needs to use the telluric and solar spectrum
provided here and change the path in `plot_fits` in line 46 and line 57.

The wavelength vector is created from the fits (which should be 1D). It uses
the keywords
   - CRVAL1: The beginning of the wavelength.
   - CDELT1: The step in wavelength.
   - NAXIS: The length of the wavelength vector.

![Example](figure1.png "An example of using plot_fits with matplotlib")