from astropy.io import fits 
file= '[].fits'
fits_file = fits.open(file)
print(fits_file)
image_data = fits_file[0].data
head = fits_file[0].header
print(head)
print(head['naxis'])
print(head['naxis1'])
print(head['naxis2'])
print(image_data)
import matplotlib.pyplot as plt 
from matplotlib.colors import LogNorm 
plt.figure()
plt.imshow(image_data, origin = 'lower',cmap='gray') 
plt.style.use('dark_background')
plt.axis('off')
plt.rcParams['axes.grid'] = False
plt.show()
