# Superformula horn visualizer

Draw a loudspeaker horn whose mouth outline comes from the superformula, see it as a contour drawing and in 3D, and take it away as a print file or a simulation mesh.

**Live page: https://brplspkr.github.io/superformula-horn/**

It is one HTML file. Everything is worked out in your browser; nothing is sent anywhere.

## What it does

- **Mouth outline** from the superformula (lobes `m`, shape `n1`, `n2`, `n3`), with mouth width, height and depth in millimetres, and 1", 1.4" or 2" throats.
- **Four wall curves**
  - OS-SE (as in Ath), for a horn in a baffle
  - R-OSSE (as in Ath), free-standing with a rolled-back lip
  - Tractrix
  - JMLC (Le Cléac'h), free-standing with a rolled-back lip
- **Mouth face / rim shape**: none, rectangle, square, circle or oval, with a blend from the superformula into that shape.
- **Views**: a contour drawing of the mouth and a 3D view with turntable and 360 spin. Colours and gradients, light and dark.
- **Random** buttons for shape, size, profile, color, or all of the geometry.
- **Print**: one solid STL with a standard throat flange, sized against 256 mm and 340 x 320 mm beds, and cut into pieces when it is too big for the bed.
- **Simulation**: a boundary-element mesh (Gmsh 2.2, with a ready-to-solve [Boundary Lab](https://github.com/JWSound/boundary-lab) project) in a zip. Shapes that mirror both ways are saved as a quarter model, and shapes that mirror one way (odd lobe counts) as a half model, so they solve faster.
- **Settings code**: one line of text that carries a whole horn, to copy, paste and share.

Print STL and the simulation mesh work for OS-SE and Tractrix. They are not built yet for R-OSSE and JMLC.

## Running it

Open the live page, or download `index.html` and open it in a browser. It loads its fonts from Google Fonts and one small library ([earcut](https://github.com/mapbox/earcut), ISC licence) from jsDelivr, so it needs a connection the first time.

## Credits

- **[Boundary Lab](https://github.com/JWSound/boundary-lab)** by John of JW Sound is the open-source loudspeaker simulation software the mesh export is made for. The zip this page saves opens straight in it: a mesh plus a project file in Boundary Lab's own format. Boundary Lab does the solving; follow its [development thread on DIYAudio](https://www.diyaudio.com/community/threads/boundary-lab.440847/).
- This page only writes files Boundary Lab can read. It contains none of Boundary Lab's code and is not part of, or endorsed by, that project.

## Notes on the maths

- Superformula: Johan Gielis.
- OS-SE and R-OSSE: the formulas from Marcel Batík's Ath horn generator. This page is not Ath and has not been checked against an Ath run.
- Tractrix: the closed-form curve, one per direction, using each direction's own mouth radius.
- JMLC: stepped out from Jean-Michel Le Cléac'h's rules (equally spaced wavefronts, wall square to each wavefront, wavefront area following the hypex law). It has not been checked against his spreadsheet.

The page draws and exports shapes. It does not simulate them: coverage figures in the readout are the wall angles, not a predicted beamwidth.
