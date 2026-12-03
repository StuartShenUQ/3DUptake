# **3DUptake Analysis**

[![Repo Size](https://img.shields.io/github/repo-size/StuartShenUQ/3DUptake)](https://github.com/StuartShenUQ/3DUptake)

**3DUptake is a Fiji/ImageJ workflow for quantifying intracellular uptake from live-cell shadow imaging datasets. The workflow combines live-cell shadow imaging, high-speeding live imaging capability of spinning-disc microscopy, automated thresholding, vesicle segmentation, and optional Cellpose-based cell segmentation to generate volumetric uptake measurements and quality-control outputs.**

---

> **Note:** 3DUptake is currently optimized for adherent cell lines and may not perform reliably on suspension cells.

Live imaging is performed by enriching the surrounding medium with fluorescent soluble cargo, with **unlabelled** cells shown as shadow. Detailed protocol of imaging acquisition can be found in these publications [JOVE](https://www.jove.com/t/62870/live-fluorescence-inverse-imaging-cell-ruffling), [JCS](link), or this [protocol](https://www.protocols.io/view/3duptake-jy6ycpzfx).

> To learn more about Cellpose-SAM, check out the cellpose official repo [Mouseland/cellpose](https://github.com/MouseLand/cellpose/).

## ⚙️ **Changelog**

Latest version can be downloaded [here](./Releases)

### v1.1 (Nov 2026)
* Added Benchamark mode for comparison with 2D analysis
* Added script to generate test image for Cellpose optimisation
* Added User Manual document
* Added option to receive push notification


#### v1.0 (May 2026)
* First release

## 📖 Documentation
📖 Full **User Manual** can be found [here](./User%20Manual.md)

🧪 **Experimental protocol** can be found on Protocols.io [here](https://www.protocols.io/view/3duptake-jy6ycpzfx)

## 🖥️ System requirements
### Hardware

- Windows, macOS, or Linux
- CUDA-compatible GPU recommended for Cellpose acceleration
- Apple Silicon GPUs supported via MPS

> The code has been tested on Windows 10/11 and MAC OS 26. Please open an issue if you have problems with installation.

---

### 🔬 Imaging Equipments

Recommended imaging systems:

- Spinning disk confocal
- Fast Airyscan
- Laser scanning confocal with resonant scanner

---

### 💾 Software Requirements

| Software | Version |
|-----------|---------|
| Fiji/ImageJ | 1.54p or later |
| Cellpose | 4.0.4 or later |
| Python | 3.9–3.12 |

---

## 💿 Installation

### Fiji installation
Fiji can be installed following this [link](https://fiji.sc/).

---

### Cellpose
> For the latest version and installation, refer to the offical Cellpose [repository](https://github.com/MouseLand/cellpose/).

Python environment is required for Cellpose segmentation. Virtual environment can be installed using [miniforge](https://github.com/conda-forge/miniforge), [Anaconda](https://www.anaconda.com/download), or python [venv](https://docs.python.org/3/library/venv.html).

#### Installation
> example using conda environment

In terminal window (Command Prompt or Terminal)
```bash
conda create --name cellpose python=3.12
```

Activate virtual python environment
```bash
conda activate cellpose
```
Install cellpose 4 (tested upto cellpose 4.0.4):
```bash
pip install cellpose==4.0.4
```

Install cellpose GUI (graphical user interface):
```bash
python -m pip install ‘cellpose[gui]’
```

Apple silicon may need to install pytorch to enable GPU support, found at https://pytorch.org/get-started/locally/
install with: pip3 install torch torchvision


#### Dependencies
Necessary dependencies will be installed during cellpose installation.
> To enable GPU acceleration on Apple Silicon equipped computers, install [pytorch](https://pytorch.org/get-started/locally/) with MPS support.
```bash
pip install torch torchvision
```

---

### BIOP/ Wrappers for Fiji
In Fiji:
```
Update... - Manage Update Sites - PTBIOP
```

> BIOP/ijl-utilities-wrapper is required to access cellpose within Fiji. More details can be found [here](https://github.com/BIOP/ijl-utilities-wrappers).

---

### Install the 3DUptake Macro
1. Download the 3DUptake.zip file from the release page

2. Extract the ZIP archive

3. Copy the 3DUptake folder into *Fiji installation folder*/scripts/Plugins

4.  Restart Fiji to load the macros

The 3DUptake should now be accessible from the Fiji - Plugins dropdown menu

## Usage

## Example Workflow

### Sample data and examples
Sample shadow imaging dataset and example output can be downloaded on [Zenodo archive](https://zenodo.org/records/23872817) (10.5281/zenodo.23872817)

## 📑 Citation
**3DUptake**

**Manuscript Submitted** Live Cell Imaging and Quantification of Peptide Uptake in Unlabelled Cells

Shen, H., Condon, N. D., Tan, S. J. H., Durek, T., de Veer, S., Craik, D. J., Stow, J. L.

**Shadow imaging**

Koh, Y. W. H., Hung, Y., Tuladhar, N., Xiao, Z., Brown, D. L., Condon, N. D., Stow, J. L. Live Fluorescence, Inverse Imaging of Cell Ruffling, and Macropinocytosis. J. Vis. Exp. (174), e62870, doi:10.3791/62870 (2021).
[Link](https://www.jove.com/t/62870/live-fluorescence-inverse-imaging-cell-ruffling)

**Cellpose**

Stringer, C., Wang, T., Michaelos, M., & Pachitariu, M. (2021). Cellpose: a generalist algorithm for cellular segmentation. Nature methods, 18(1), 100-106.
[Link](https://www.nature.com/articles/s41592-020-01018-x)

**Cellpose-SAM**

Pachitariu, M., Rariden, M., & Stringer, C. (2025). Cellpose-SAM: superhuman generalization for cellular segmentation. bioRxiv.
[Link](https://www.biorxiv.org/content/10.1101/2025.04.28.651001v1)

## Funding
- The National Health and Medical Research Council of Australia
- The Australian Research Council Centre of Excellence for Quantum Biotechnology (QUBIC)
- The Australian Research Council Centre of Excellence for Innovations in Peptide and Protein Science (CIPPS)
- The Chan Zuckerberg Initiative DAF, an advised fund of Silicon Valley Community Foundation.

## Acknowledgement
The authors acknowledge the IMB Advanced Microscopy Platform for access to specialised optical imaging instrumentation, associated computational analysis resources, and expert staff support.

## License
BSD 3-Clause License
