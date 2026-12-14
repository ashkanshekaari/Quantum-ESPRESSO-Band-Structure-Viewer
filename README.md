# Quantum ESPRESSO Band-Structure Viewer
QE Band Structure Viewer is a standalone graphical application for visualizing electronic band structures calculated using Quantum ESPRESSO. The application provides an intuitive graphical interface for processing NSCF input and output files and generating electronic band structure plots.

**A graphical application for electronic band structure visualization using Quantum ESPRESSO.**

[![https://doi.org/10.5281/zenodo.25129017](https://doi.org/10.5281/zenodo.25129017.svg)](https://doi.org/10.5281/zenodo.25129017)

**Version:** 1.0.0  
**Developer:** Ashkan Shekaari  
**ORCID:** [0000-0002-7434-467X](https://orcid.org/0000-0002-7434-467X)  
**License:** CC BY-ND 4.0

### Overview

QE Band Structure Viewer is a standalone graphical application designed to process Quantum ESPRESSO NSCF calculations and visualize electronic band structures.

### Features

- Graphical user interface.
- Automatic Fermi energy detection.
- Spin-polarized and spin-unpolarized band visualization.
- High-symmetry point labels for explicit band paths.
- Support for Quantum ESPRESSO k-point configurations.
- Standalone executable distribution.

### System Requirements

- Linux x86_64


### Input Data

The application accepts `nscf.in` and `nscf.out` files of Quantum ESPRESSO as input.

Two sample `nscf.in` and `nscf.out` files is provided in the `examples` directory to help users test the software.

Download the sample files and load it into the application to explore its functionality.


### Installation

Download the executable from the Releases section.

On Linux, make the downloaded file executable:

```bash
chmod +x QE-Band-Structure-Viewer
./QE-Band-Structure-Viewer
```

Alternatively, right-click the executable file and select `Execute`.

### Output

The application automatically generates a two-column numerical data file named `bands.dat`.


### Author

**Ashkan Shekaari, Ph.D.**

ORCID: https://orcid.org/0000-0002-7434-467X

### Version

1.0.0

### License

CC BY-ND 4.0

### Video Tutorial

Watch the following video to learn how to use QE Band Structure Viewer:

[how_to_run.mp4](https://github.com/ashkanshekaari/Quantum-ESPRESSO-Band-Structure-Viewer/issues/1#issue-6967256389)

