NDKmol is primarily a mobile app, but it also has a working desktop edition.

Comparing with other desktop molecular viewers, this one is clearly minimalistic.
It can display PDB files (preferably with secondary structure in the file) and electron density (maps in CCP4 format).

Compilation from sources requires only GLUT (or freeglut) and zlib: `cmake . && make`.

For now the only way to open files is to specify them as command line arguments:

    ndkmol data/3eml.pdb data/3eml.ccp4.gz

See pop-up menu (right mouse button) for all available options (note keyboard shortcuts `[]`).
Use mouse to rotate, shift (also keyboard arrows), zoom (also `+`/`-`), change slab, map contour level and radius. Try it - left and middle mouse buttons, with no modifier or with Shift or with Ctrl.