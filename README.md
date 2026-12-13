# CuZn2InS4: DFT and SCAPS-1D data

Data from the paper:

**Investigation on the Electronic, Optical, Mechanical, and Photovoltaic Properties of CuZn2InS4 Quaternary Chalcogenide**
Namrata A. Tukadiya and Prafulla K. Jha
*ACS Applied Energy Materials* (2026). https://doi.org/10.1021/acsaem.6c01592

## Main results
| Property | Value |
|---|---|
| Structure | Tetragonal, space group I-42m (No. 121), a = 5.506 A, c = 11.050 A |
| Band gap | 1.03 eV (PBE+U), 1.94 eV (HSE06), direct |
| Bulk / shear / Young's modulus | 68.35 / 28.44 / 74.92 GPa |
| Simulated device | Al/FTO/CdS/CuZn2InS4/Cu2O/Ni |
| SCAPS-1D | Voc 1.74 V, Jsc 13.79 mA/cm2, FF 77.93 %, PCE 18.72 % |

Device values are simulated, not experimental measurements.

## Contents
| Folder | Files |
|---|---|
| `dft/relaxation_PBE` | VASP inputs and relaxed structure |
| `dft/bands_PBE+U` | Inputs, band data and band gap |
| `dft/dos_PBE+U` | Inputs, total and partial density of states |
| `dft/elastic_PBE+U` | Inputs and elastic tensor |
| `scaps` | Final J-V result (`final_device.iv`), parameter sweeps and energy bands |

The data here are for the PBE and PBE+U steps and the device simulation. HSE06 outputs are not included.

VASP `POTCAR` files are not included because of the VASP licence. Use your own PAW potentials for Zn, In, Cu and S.

## Citation
If you use these data, please cite the paper above (DOI: 10.1021/acsaem.6c01592).
