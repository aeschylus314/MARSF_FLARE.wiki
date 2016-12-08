This python code will take MARS-F linear plasma fluid response results, and export them as an R-Z-Phi grid that can be read in using the splineB routine in the FLARE grid generator module. These grids can then be used in EMC3-EIRENE simulations.

Needed MARS-F Input Files:

To use the code, edit these variables to your liking:
* b0 = Magnetic Axis field value in Tesla
* r0 = Magnetic axis radial position
* n = Toroidal symmetry number
* deltaphi_rad = defines toroidal alignment of top and bottom coils
* nchi= Harmonic space resolution for MARS-F results, should be a large number >1000
* numR = Resolution in radial direction of output file
* numZ = Resolution in Z direction of output file
* numPhi = Resolution in Phi direction of output file
* R_min = Minimum Radius of output grid
* R_max = Maximum Radius of output grid
* Z_min = Minimum height of output grid
* Z_max = Maximum height of output grid

R_min, R_max, Z_min, Z_max, numR, numZ, numPhi, and n all need to match between this script and the layout.dat input file to FLARE in bfield.conf. 