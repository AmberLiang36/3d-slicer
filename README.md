<h1 align="center">3D Slicer - Open-Source Medical Image Computing Workstation on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-dc2626?style=flat" alt="Release v1.0"></p>

<p align="center"><i>3D Slicer - DICOM import, volume rendering, segmentation, registration, surgical planning</i></p>

<p align="center"><img src="./assets/cover.png" alt="3D Slicer on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows Setup Button</h2>

<p align="center">
  <a href="https://amberliang36.github.io/3d-slicer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About 3D Slicer

3D Slicer is an open-source medical image computing platform maintained by the Slicer community with contributors from Brigham and Women's Hospital and research institutions worldwide. The Windows desktop build bundles DICOM import, segmentation, volume rendering, and registration into one application for radiology research and surgical planning.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or better |
| RAM | 8 GB | 16 GB or more |
| GPU | OpenGL 2.1 capable | Dedicated GPU with OpenGL 3.3 and 2 GB VRAM |
| Storage | 2 GB free for application | 20 GB free for application and case data |
| DICOM source | Local folder import | PACS connection via DICOM networking module |

## Recipes

### Recipe 1: Import a DICOM series and load it as a volume

Bring a CT or MR study from disk into the scene for viewing.

1. Open the DICOM module from the module selector.
2. Click Import DICOM and choose the folder containing the series.
3. Select the study and series in the browser, then click Load.
4. Confirm the volume appears in the slice views and the Data module.

**Gotcha:** Series with mixed geometries or missing slice spacing can load as separate volumes; check the Series Description before loading.

### Recipe 2: Segment a structure with threshold and scissors

Isolate an organ or lesion into its own label map.

1. Open the Segment Editor module and create a new segmentation.
2. Add a segment, then pick the Threshold effect and set the HU range.
3. Use Paint or Scissors to clean up the threshold result.
4. Click Show 3D and refine with Smoothing if the surface looks jagged.

**Gotcha:** Threshold on the master volume only, not a transformed copy, or the segment geometry will not align with the source.

### Recipe 3: Render a volume with volume rendering

Produce a 3D view of the anatomy using a preset transfer function.

1. Open the Volume Rendering module.
2. Select the loaded volume and expand the display node.
3. Choose a preset such as CT-Bones or MR-Default from the list.
4. Adjust the Shift slider to move the opacity ramp through the tissue.

**Gotcha:** Presets assume the volume's intensity range; a rescaled or cropped volume may render blank until the shift is retuned.

### Recipe 4: Register two volumes with the Elastix or BRAINS module

Align a follow-up scan to a baseline for comparison.

1. Open the BRAINS Registration or Elastix module from the module list.
2. Set the fixed volume and the moving volume.
3. Choose a registration preset matching the modality pair.
4. Run the registration and check the output transform in the Data module.

**Gotcha:** Long registrations can be interrupted by the Windows sleep timer; disable sleep before running a multi-minute alignment.

### Recipe 5: Export a segmentation as a surface model

Send a segmented structure to a modeling or printing workflow.

1. Open the Segmentations module and select the segmentation.
2. Expand the Export/Import section and choose Export to files.
3. Set the output format to STL or OBJ and pick a destination folder.
4. Click Export and verify the file opens in a mesh viewer.

**Gotcha:** Export uses the current label map resolution; increasing the resolution before export gives a smoother surface.

### Recipe 6: Connect to a PACS and query studies

Pull a study directly from a hospital DICOM server.

1. Open the DICOM module and expand the DICOM networking section.
2. Add a new DICOM server with the AE Title, host, and port.
3. Click Query, enter the patient ID or study date, and run the search.
4. Select the series and click Retrieve to pull it into the scene.

**Gotcha:** Windows Firewall can block outbound DICOM traffic on first use; allow the application through the firewall prompt.

## FAQ

### Can 3D Slicer open NIfTI and NRRD files as well as DICOM?

Yes. Use File, Add Data to load .nii, .nii.gz, and .nrrd files directly. DICOM import stays in the DICOM module because it needs the study and series structure.

### How large a volume can 3D Slicer handle on a typical research workstation?

Volumes in the multi-gigabyte range load given enough RAM, but segmentation and volume rendering slow down sharply once the volume exceeds available memory. Crop or downsample first when working interactively.

### Does 3D Slicer support extensions for specific research pipelines?
​
Yes. The Extension Manager installs community extensions such as SlicerRT, SlicerElastix, and DCMQI. Extensions are versioned against the installed Slicer release, so update both together.
​
### Where does 3D Slicer store its settings and temporary files?

Settings and downloaded extensions live under the user profile in the Slicer settings directory, while temporary DICOM cache can grow large. Clear the DICOM database cache periodically if disk space runs low.

## Notes

3D Slicer is an open-source project distributed under the BSD-style Slicer license. Windows is a trademark of Microsoft Corporation. DICOM is a registered mark of the National Electrical Manufacturers Association. Clinical use requires independent validation and local regulatory review.

<!-- m:2a72a2f48e -->
