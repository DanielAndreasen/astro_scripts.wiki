## Introduction
This I find to be a very powerful and handy tool. It simply
plot a fits file and leave you in pan mode (matplotlib).

There exists some features if you need it envoked with different keywords.

## Keywords
* `<filename>`: The FITS file (only non-optional keyword).
* `-t`: Plot a telluric spectrum (only available from 1µm-2.5µm). This spectrum is from TAPAS.
* `-s`: Plot the Solar spectrum. This is from [BASS2000](http://bass2000.obspm.fr/home.php).
* `-m`: Plot a model (need to specify the PATH to the model). If `-m` and `-s` is specified, only the model will be plotted.
* `-l`: Plot vertival lines (multiple seperated with a space).
* `-r`: RV shift the spectrum (unit: km/s).
* `-r1`: RV shift the model/Sun (unit: km/s).
* `-r2`: RV shift the tellurics (unit: km/s).
* `-c`: Calculate a CCF, find the RV and correct for either
    1. `0`: Nothing.
    2. `s`: The solar spectrum.
    3. `m`: The model spectrum.
    4. `t`: The telluric spectrum.
    5. `2`: If the telluric and solar/model is specified, find CCF for both.
* `-h`: Print help text

## Prepare the spectra
The spectra should be 1D containing the flux. The data need to be on a regular wavelength grid (see [[ ASCII 2 FITS ]]).
The wavelength vector is created from the fits. It uses the following keywords from the header:
   - CRVAL1: The beginning of the wavelength.
   - CDELT1: The step in wavelength.
   - NAXIS: The length of the wavelength vector.

## Explaining the figure
<img src="https://github.com/DanielAndreasen/astro_scripts/blob/master/figure1.png" />