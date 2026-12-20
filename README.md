# FITS to Image: Multi-Filter Sky Imaging from MAST

A Python tool that turns astronomical FITS files from the ESO Digitized Sky Survey (DSS) archive into viewable images, for any sky coordinates, one filter at a time. Comparing the same object across wavelengths (for example infrared vs blue visible light) shows which structures in nebulae, galaxies and clusters are visible in which part of the spectrum.

<table>
  <tr>
    <td align="center">
      <img src="veilnebulablue.png" width="400"><br>
      <em>Veil Nebula, DSS-2-blue</em>
    </td>
    <td align="center">
      <img src="veilnebulared.png" width="400"><br>
      <em>Veil Nebula, DSS-2-red</em>
    </td>
    <td align="center">
      <img src="veilnebulair.png" width="400"><br>
      <em>Veil Nebula, DSS-2-infrared</em>
    </td>
  </tr>
</table>

## What it does

- Takes a FITS file for any set of coordinates
- Reads the image data with Astropy
- Renders an image with Matplotlib

## Filters
| Filter | Wavelength (nm) | 
|--------|------------|
| DSS-2-red | 640-658 |
| DSS-2-blue | around 450 |
| DSS-2-infrared | 700-900 |

## Why

JWST and other telescopes observe the same object in many wavelength filters, and each filter shows different physics: infrared light passes through dust that blocks visible light, while blue light highlights hot young stars. Seeing the filters side by side makes that difference visible, rather than just something described in a textbook.

## Requirements

- Python 3.14.7+
- [Astropy](https://www.astropy.org/)
- [Matplotlib](https://matplotlib.org/)
- NumPy

## Limitations and ideas for future work

- Does not yet retrieve the fits file from a survey itself, the file must be saved by the user.
- Images are displayed in greyscale, not combined into a colour composite.
- Could combine three filters into an RGB composite image?

## Acknowledgements

Images from the Digitized Sky Survey, retrieved from the ESO archive.

## Author

Eleanor Males · [GitHub link] · [LinkedIn link]
