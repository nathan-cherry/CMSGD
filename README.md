# Coastal Monitoring Scene Graph Dataset (CMSGD)

The **Coastal Monitoring Scene Graph Dataset (CMSGD)** is a specialized computer vision dataset designed for environmental monitoring and coastal geomorphology research. It provides high-fidelity annotations for complex coastal scenes, mapping the relationships between geological features, vegetation, and man-made structures.

## Dataset Structure

To accommodate different research and implementation needs, the dataset is provided in two primary formats:

### 1. Full Dataset
This directory contains the complete collection of imagery and a consolidated annotation file. This is the recommended format for training large-scale models.
* **`images/`**: A single directory containing all unique image files in the dataset.
* **`CMSGD_Full_Annotations.xml`**: A single, comprehensive XML file containing all scene graph data, labels, and metadata for every image in the collection.

### 2. Individual Datapoints
This directory is structured for modular use, allowing researchers to inspect or download specific scene instances without overhead.
* **`[Image_Name]/`**: Each scene has its own dedicated folder.
    * **`[Image_Name].[ext]`**: The original image file.
    * **`[Image_Name]_annotation.xml`**: A specific XML file containing only the scene graph data and metadata relevant to that particular image.

---

## Original Imagery & Acknowledgments
The imagery in this dataset is sourced from national coastal monitoring efforts. If your research requires access to the **additional raw imagery** or original high-resolution datasets, please contact the following initiatives:

* **The Coastie Initiative**: [https://coastiecanada.ca](https://coastiecanada.ca)
* **GeoReach**: [https://georeach.ca](https://georeach.ca)

