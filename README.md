# From Cross-Sectional CT to Dynamic Insights: Pseudotime-Based Modeling of Lung Nodule Progression

![OpenReview](https://img.shields.io/badge/OpenReview-8C1515?style=flat&logo=OpenReview&logoColor=white](https://openreview.net/forum?id=PutMtzGGWV))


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
conda create -n clip_nodule python=3.10 -y 
conda activate clip_nodule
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

### 3. :file_folder:Data Requirement
- TODO

## :broom: Data Preprocessing
- Nodule detection
- FMCIB feature extraction

## :broom: Modelling


## Acknowledgements
This project is based on the code from the following repository:
- [sctour](https://github.com/LiQian-XC/sctour)
- [foundation-cancer-image-biomarker](https://github.com/AIM-Harvard/foundation-cancer-image-biomarker/tree/master)


## CONTACT
If you have any questions, please don't hesitate to contact us at luotingzhuang@g.ucla.edu.
