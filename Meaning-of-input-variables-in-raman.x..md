## Input variables for raman.in
### Program: raman.x
***

* `&inputraman` - A namelist includes input variables for the Raman calculation.
* `prefix` - Filenames of output data of Quantum ESPRESSO.
* `outdir` - Directory name of output files.
* `fil_dvec` - File name of dipole vectors calculated by `bands_mat.x`.
* `fil_elph` - File name of electron-phonon matrix elements calculated by `ph_mat.x`.
* `sorb` - `.true.` is set if SCF calculation considers spin-orbit interaction. The default is `.false.`.
* `circular_pol` - `.true.` is set for calculating Raman spectra for circularly-polarized light. The default is `.false.`.
* `nonpol` - `.true.` is set for calculating Raman spectra for non-polarized light. The default is `.false.`.
* `plot_matele_opt` - `.true.` is set for plotting the dipole vectors. The default is `.false.`.
* `plot_matele_elph` - `.true.` is set for plotting the electron-phonon matrix elements. The default is `.false.`.
* `plot_raman_k` - `.true.` is set for plotting the Raman matrix element. The default is `.false.`.
* `prefix` - Filenames of output data of QE.
* `prefix` - Filenames of output data of QE.
