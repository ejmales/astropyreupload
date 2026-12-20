# FITS to Image: Multi-Filter Sky Imaging from MAST

A Python tool that turns astronomical FITS files from the [MAST portal](https://mast.stsci.edu/) into viewable images, for any sky coordinates, one filter at a time. Comparing the same object across wavelengths (for example infrared vs blue visible light) shows which structures in nebulae, galaxies and clusters are visible in which part of the spectrum.

<table>
  <tr>
    <td align="center">
      <img src="ngc2070.png" width="400"><br>
      <em>NGC 2070, visible light (F[xxx]W)</em>
    </td>
    <td align="center">
      <img src="ngc2070red.png" width="400"><br>
      <em>NGC 2070, infrared (F[xxx]W)</em>
    </td>
  </tr>
</table>

## What it does

- Takes a FITS file for any set of coordinates
- Reads the image data with Astropy
- Renders an image with Matplotlib

## Why

JWST and other telescopes observe the same object in many wavelength filters, and each filter shows different physics: infrared light passes through dust that blocks visible light, while blue light highlights hot young stars. Seeing the filters side by side makes that difference visible, rather than just something described in a textbook.

## Requirements

- Python 3.14.7+
- [Astropy](https://www.astropy.org/)
- [Matplotlib](https://matplotlib.org/)
- NumPy

## Limitations and ideas for future work

- Does not yet retrieve the fits file from MAST itself, the file must be saved by the user.
- Images are displayed in greyscale, not combined into a colour composite
- Could combine three filters into an RGB composite image?

## Acknowledgements

Data from the Mikulski Archive for Space Telescopes (MAST), operated by STScI.

## Author

Eleanor Males · [GitHub link] · [LinkedIn link]
