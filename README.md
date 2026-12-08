# Desikan-Killiany Cortical Atlas: an interactive learning tool

**Open the atlas:** https://zavalian1.github.io/BD2-cortical-training/BD2_dk_cortical_training.html

This is a learning tool developed by Dr. Artemis Zavaliangos-Petropulu to help trainees involved in the cortical QC for the BD2 Neuroimaging Working Group. Efforts to QC the BD2 FreeSurfer data are led by Dr. Zavaliangos-Petropulu and Dr. Julia Plank at UCLA using an adapted version of the ENIGMA FreeSurfer QC.

It teaches the 34 cortical regions of the Desikan-Killiany atlas (FreeSurfer's `aparc` parcellation), in the same colors used in the ENIGMA cortical QC template.

## What it does

The atlas has two views, matching the two parts of ENIGMA cortical QC:

- **External cortical:** a 3D brain surface you can rotate and zoom, with buttons for the standard lateral, medial, superior, inferior, anterior and posterior views.
- **Internal cortical:** axial, coronal and sagittal slices with the cortical ribbon colored by region. Click or drag to move the crosshair, and scroll to step through slices.

In both views you can:

- **Hover** over the cortex to see the region's name, hemisphere, lobe and FreeSurfer label (for example `ctx-lh-precuneus`).
- **Highlight a region** by clicking its name in the side panel. In the internal view, the **L** and **R** buttons jump to that region in each hemisphere.
- **Quiz yourself** with "Quiz me", which asks you to click a named region, such as the right pars triangularis. Labels are hidden during the quiz.

The page is a single self-contained file. It works offline, needs nothing installed, and runs in any current web browser.

## A note on the internal view

By default, the internal view uses the FSL MNI152 template brain rather than a FreeSurfer subject. Gray matter is segmented from the displayed image and labeled with a Desikan-Killiany atlas built on that template, so region borders are approximate and can be a few millimetres off. The insula comes from the AAL atlas because the template-space Desikan-Killiany volume doesn't include it. The external and internal views use different source data, so a region's border can sit in a slightly different place in each.

Use it to learn where the regions are and what they look like. It is not a reference for judging the exact boundaries in a subject's FreeSurfer output.

## Credits and data sources

- **Desikan-Killiany atlas:** Desikan RS, et al. (2006). An automated labeling system for subdividing the human cerebral cortex on MRI scans into gyral based regions of interest. *NeuroImage*, 31(3), 968–980.
- **Surface mesh and parcellation (external view):** fsaverage5 surfaces and `aparc` labels from the [ENIGMA Toolbox](https://github.com/MICA-MNI/ENIGMA) (BSD 3-Clause License). Larivière S, et al. (2021). The ENIGMA Toolbox: multiscale neural contextualization of multisite neuroimaging datasets. *Nature Methods*, 18, 698–700.
- **fsaverage surface:** Fischl B, et al. (1999). High-resolution intersubject averaging and a coordinate system for the cortical surface. *Human Brain Mapping*, 8(4), 272–284.
- **Template brain, Desikan-Killiany volume and AAL volume (internal view):** from [neuroparc](https://github.com/neurodata/neuroparc) (Apache License 2.0). Lawrence RM, et al. (2021). Standardizing human brain parcellations. *Scientific Data*, 8, 78.
- **AAL atlas (insula):** Tzourio-Mazoyer N, et al. (2002). Automated anatomical labeling of activations in SPM using a macroscopic anatomical parcellation of the MNI MRI single-subject brain. *NeuroImage*, 15(1), 273–289.
- **MNI152 template:** Montreal Neurological Institute, in the version distributed with FSL.
- **Region colors and QC protocol:** [ENIGMA cortical QC protocol](https://enigma.ini.usc.edu/protocols/imaging-protocols/) and the ENIGMA cortical QC template.
- **3D rendering:** [plotly.js](https://github.com/plotly/plotly.js) (MIT License).

The code for this tool was written with the help of Claude (Anthropic), under the direction of Dr. Artemis Zavaliangos-Petropulu, who reviewed and tested the result.
