## Introduction
This script converts some ASCII data (wavelength and flux) to a 1D FITS file with the flux interpolated to a regular wavelength grid. The wavelength information is stored in the header.

This is the tool the use before you start using [[ Plot fits ]].

## Keywords
There is a few keywords that can be envoked, but the user only needs to provide the input file with the ASCII data. Here follows a description:

* `input`: This is the input file. First column should be wavelength and second column the flux.
* `-o`: With this keyword the output FITS can be specified. Be default the output will have the same name with a `.fits` extension.
* `-d`: This keyword control the wavelength spacing in the interpolation. By default this is `0.01Å`.
* `-u`: At the moment you can specify either `n` (for nanometer) or `a` for Ångstrøm. The output will always be assumed Å. The unit keyword is for the input.


## Example
Say I have a four column data file (`input.dat`), first column contain the wavelength (in Å), second column the flux, third and fourth column contain tellurics and the division of the second and third column, respectively. This data file I want to convert into the 1D spectra with a smpling of `0.1Å`. I simply write

    ascii2fits.py -d 0.1 input.dat

The output will then be the 1D spectra called `input.fits`.