# Neutron spectroscopy of a burning plasma: hands-on

The hands-on notebook from the York CDT short course *Nuclear diagnostics of burning ICF plasmas*
(December 2026). You measure an ion temperature, a hot-spot velocity and an areal density from neutron
spectra, the way it is done at NIF, using [NeSST](https://github.com/aidancrilly/NeSST) (the Neutron
Scattered Spectra Tool).

- **Part A:** fit a DT peak in energy space.
- **Part B:** build a neutron time-of-flight detector one piece at a time, then fit through it.
- **Part C:** fit four synthetic "shots" made by a neutron-transport code, then get the areal density
  from the downscattered neutrons.

## The lectures

The two lectures that come before the hands-on session, as PDFs (one page per slide; animations shown
as a single frame):

- [Lecture 1: nuclear diagnostics of burning ICF plasmas](slides/burn-diagnostics-intro.pdf)
- [Lecture 2: research highlights](slides/burn-diagnostics-research.pdf)

## Run it in Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aidancrilly/icf-nuclear-diagnostics-tutorial/blob/main/tutorial.ipynb)

1. Open the notebook with the badge above.
2. The first code cell installs NeSST (about 30 s).
3. Parts A and B need no files. For Part C, download `shot_A.npz` … `shot_D.npz` from this repository
   (open each file, then use the download button), and select all four when the upload cell asks for them.
4. To keep your work, use **File → Save a copy in Drive**.

## Run it locally

```bash
git clone https://github.com/aidancrilly/icf-nuclear-diagnostics-tutorial.git
cd icf-nuclear-diagnostics-tutorial
pip install NeSST jupyter
jupyter lab tutorial.ipynb
```

The data files sit next to the notebook, so Part C finds them without an upload.

## The data

`shot_A.npz` … `shot_D.npz` are synthetic neutron time-of-flight traces of four implosions, computed with
a 1D neutron-transport code: a hot spot whose temperature falls from the centre outwards, inside a dense
DT shell. Each was recorded by the detector you build in Part B, and each file holds that detector's
parameters with the trace (`t_ns`, `signal`, `sigma`).
