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

- Takes a set of sky coordinates (or an object name) as input
- Retrieves the matching FITS data from MAST
- Reads the image data with Astropy and scales it for display
- Renders an image for each available filter with Matplotlib
- [Saves the images to `output/` / displays them side by side, whichever your code does]

## Why

JWST and other telescopes observe the same object in many wavelength filters, and each filter shows different physics: infrared light passes through dust that blocks visible light, while blue light highlights hot young stars. Seeing the filters side by side makes that difference visible, rather than just something described in a textbook.

## Requirements

- Python 3.[x]+
- [Astropy](https://www.astropy.org/)
- [Matplotlib](https://matplotlib.org/)
- NumPy
- [Astroquery, if you use it to download from MAST]

```bash
pip install astropy matplotlib numpy [astroquery]
```

## Usage

```bash
python [your_script_name].py
```

[Show exactly how you give it the coordinates. For example:]

```python
# Example: [object name] at RA = [..], Dec = [..]
make_images(ra=[..], dec=[..])
```

## Example results

| Filter | Wavelength | What it shows |
|--------|------------|---------------|
| [e.g. F200W] | [e.g. near-infrared] | [e.g. dust-penetrating structure] |
| [e.g. F090W] | [e.g. visible/blue] | [e.g. hot young stars] |

<!-- Add 1-2 sentences on something you actually observed, e.g. "In [object], the dark dust lanes visible in blue light become transparent in the infrared, revealing background stars." -->

## How it works

1. **Query:** coordinates are sent to MAST to find observations covering that position.
2. **Download:** the FITS files for each filter are fetched.
3. **Read:** Astropy loads the pixel data and header (which holds the filter and instrument information).
4. **Scale:** [describe your scaling, e.g. percentile clipping, log or asinh stretch] so faint structure is visible.
5. **Plot:** Matplotlib renders each filter as an image.

## Limitations and ideas for future work

- [e.g. Only handles one observation per filter at a time]
- [e.g. Images are displayed in greyscale, not combined into a colour composite]
- Possible extension: combine three filters into an RGB composite image

## Acknowledgements

Data from the Mikulski Archive for Space Telescopes (MAST), operated by STScI.

## Author

Eleanor Males · [GitHub link] · [LinkedIn link]
