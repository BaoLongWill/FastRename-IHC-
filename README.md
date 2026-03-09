# IHC Image Renamer

## Overview

The **IHC Image Renamer** is a lightweight Python tool designed to standardize image filenames generated during immunohistochemistry (IHC) experiments.

Histology and microscopy workflows often produce large numbers of images across different markers, antibody dilutions, magnifications, and experimental conditions. When filenames are inconsistent or incomplete, it becomes difficult to organize datasets, trace experimental parameters, or share data with collaborators.

This tool automatically renames images using a structured filename format based on experimental metadata. By enforcing a consistent naming convention, it improves reproducibility, traceability, and dataset organization.

The tool is implemented in Python using **Jupyter widgets**, allowing researchers to run it locally without installing complex software.

---

# Motivation

During IHC experiments, microscopy images are often saved directly from imaging software with default or inconsistent filenames.

Common problems include:

* missing experimental information in filenames
* inconsistent naming conventions between experiments
* difficulty tracking antibody conditions or magnification
* challenges organizing large datasets for analysis or figure preparation

Standardizing filenames at the time of data organization helps ensure that experimental information remains linked to the image files throughout the analysis workflow.

The **IHC Image Renamer** was developed to simplify this process.

---

# Filename Structure

Images are renamed using the following template:

```id="ihc_name_format"
Marker_Dilution_RetrievalBuffer_Magnification_Purpose_UserCode_Date_IMG###
```

Example:

```id="ihc_name_example"
CD3_1-200_Citrate_20x_CellCount_JHN_20260309_IMG001.tif
```

This structure ensures that important experimental parameters are directly encoded in the filename.

---

# Metadata Fields

The following metadata fields are used to construct the filename:

| Field           | Description                                    |
| --------------- | ---------------------------------------------- |
| Marker          | Target protein or antibody marker              |
| Dilution        | Antibody dilution used in the experiment       |
| RetrievalBuffer | Antigen retrieval buffer                       |
| Magnification   | Microscope magnification (e.g., 10x, 20x, 40x) |
| Purpose         | Experimental purpose or analysis type          |
| UserCode        | Initials or code identifying the researcher    |
| Date            | Automatically generated experiment date        |
| IMG###          | Sequential image numbering                     |

---

# Features

* Drag-and-drop image upload
* Supports common microscopy image formats

  * TIFF
  * PNG
  * JPEG
* Automatic date generation
* Sequential numbering of images
* Standardized experimental metadata fields
* Easy-to-use interface via Jupyter widgets


---

# Requirements

* Python 3.8+
* Jupyter Notebook or JupyterLab
* ipywidgets
* pandas

---

# How to Use

1. Launch the notebook containing the tool.
2. Upload microscopy images (TIFF, PNG, or JPEG).
3. Enter the experimental metadata:

   * Marker
   * Antibody dilution
   * Retrieval buffer
   * Magnification
   * Experimental purpose
   * User code
4. Click **Rename**.
5. The tool will automatically rename and export the images with standardized filenames.

---

# Example Use Case

Suppose you performed a CD3 IHC experiment with the following conditions:

* Dilution: 1:200
* Retrieval buffer: Citrate
* Magnification: 20x
* Purpose: Cell counting
* User code: JHN

The tool will automatically generate filenames such as:

```id="example_output"
CD3_1-200_Citrate_20x_CellCount_JHN_20260309_IMG001.tif
CD3_1-200_Citrate_20x_CellCount_JHN_20260309_IMG002.tif
CD3_1-200_Citrate_20x_CellCount_JHN_20260309_IMG003.tif
```

---

# Benefits

Using standardized filenames helps:

* organize large image datasets
* simplify data sharing with collaborators
* improve reproducibility of experiments
* facilitate downstream image analysis
* streamline figure preparation for publications

---

# Limitations

This tool standardizes filenames but does not modify the image content or metadata within the file itself. Experimental records should still be maintained in laboratory notebooks or electronic lab management systems.

---

# Author

Long Nguyen
Institute of Biotechnology
National Taiwan University

Research interests:

Spatial biology
Multiplex tissue imaging
Tumor immune microenvironment
Translational biomarker discovery
