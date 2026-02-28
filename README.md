# From Cross-Sectional CT to Dynamic Insights: Pseudotime-Based Modeling of Lung Nodule Progression

[![OpenReview](https://img.shields.io/badge/OpenReview-8C1515?style=flat&logo=OpenReview&logoColor=white)](https://openreview.net/forum?id=PutMtzGGWV)

**Luoting Zhuang<sup>1</sup>, Linh M. Tran<sup>23</sup>, Ashley E. Prosper<sup>1</sup>, William Hsu<sup>1</sup>**

<sup>1</sup>Medical & Imaging Informatics, Department of Radiological Sciences, David Geffen School of Medicine at UCLA, Los Angeles, CA;  

<sup>2</sup>Department of Medicine, Division of Pulmonology and Critical Care, David Geffen School of Medicine at UCLA, Los Angeles, CA

<sup>3</sup>VA Greater Los Angeles Healthcare System, Los Angeles, 90073, CA, USA



## :rocket:Getting Started
### 1. :hammer_and_wrench:Setup Environment
#### Option 1: Docker container
```bash
docker run --shm-size=8g --gpus all -it --rm -p 1234:1234 -v .:/workspace -v /etc/localtime:/etc/localtime:ro nvcr.io/nvidia/pytorch:24.03-py3
```
- If you use `-v .:/workspace` as shown above, Docker will map the **current directory** to `/workspace` inside the container.
- To map a different folder to a specific path in a docker container, you can replace `-v .:/workspace` with `-v /path/to/local/folder:/path/in/container`.
- `-p 1234:1234` can be modified to match your preferred host and container ports as needed.

#### Option 2: Conda environment
```bash
conda create -n pseudotime python=3.10 -y 
conda activate pseudotime
conda install pytorch torchvision torchaudio pytorch-cuda=12.1 -c pytorch -c nvidia

```
### 2. :package:Clone the Repository and Install Packages
1. Go to the folder you want to store the code and clone the repo
```bash
git clone https://github.com/luotingzhuang/Pseudotime4Nodules.git
cd Pseudotime4Nodules
```

2. Install all of the required Python packages using the following command line.
```bash
pip install -r requirements.txt
```

## :gear: Pipeline
### 1. :dart:Nodule detection
We used two existing nodule-detection algorithms.
- [MONAI](https://catalog.ngc.nvidia.com/orgs/nvidia/teams/monaitoolkit/models/monai_lung_nodule_ct_detection?version=0.6.8)
- [Liao et al.](https://github.com/lfz/DSB2017)

While MONAI generates outputs in world coordinates, the method by Liao et al. utilizes physical coordinates. Consequently, we mapped the physical coordinates to the world coordinate system to ensure consistency.
### 2. :test_tube:FMCIB feature extraction
We used a [foundation model](https://github.com/AIM-Harvard/foundation-cancer-image-biomarker/tree/master) for extracting nodule features.
This model takes the CT scan and world coordinates of the nodule, and outputs a 4,096-dimensional feature embedding.
A tutorial for feature extraction can be found [here](https://aim-harvard.github.io/foundation-cancer-image-biomarker/getting-started/quick-start/).

In the ``features`` folder, we provided the FMCIB features for 2,487 nodules from the [Duke Lung Cancer Screening](https://zenodo.org/records/13799069) data, and for temporal nodules for 49 cases in the [National Lung Screening Trial](https://www.cancerimagingarchive.net/collection/nlst/) data.
### 3. :brain:Modelling
We provided a tutorial for modeling 
- [graph-based trajectory inference method (diffusion pseudotime)](https://github.com/luotingzhuang/Pseudotime4Nodules/blob/main/tutorials/Graph-based%20Tutorial.ipynb) [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://drive.google.com/file/d/1BUDvNceWSNdD11wQ8FeEZp8TpTRS6GZb/view?usp=sharing)
- [deep learning-based trajectory inference method (VAE+NODE)](https://github.com/luotingzhuang/Pseudotime4Nodules/blob/main/tutorials/DL-based%20Tutorial.ipynb)[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://drive.google.com/file/d/1lGSuey7CthM-6W035D7AfUevRA1W2Yjd/view?usp=sharing)

## Acknowledgements
This project is based on the code from the following repository:
- [sctour](https://github.com/LiQian-XC/sctour)
- [scanpy](https://scanpy.readthedocs.io/en/stable/)

## CONTACT
If you have any questions, please don't hesitate to contact us at luotingzhuang@g.ucla.edu.
