This repository provides the implementation of our proposed approach, Trans-FZKAN, along with several state-of-the-art (SOTA) deep learning models used for comparative evaluation in cardiac MRI segmentation.

The repository is organized into two main folders, corresponding to the datasets used in our experimental evaluations:

1. ACDC Dataset

The Automated Cardiac Diagnosis Challenge (ACDC) dataset was collected at the University Hospital of Dijon, France, and introduced as part of the MICCAI 2017 ACDC challenge. It comprises 150 patients, including 100 training cases and 50 testing cases. The dataset provides cardiac MRI sequences with corresponding annotations for the segmentation of the right ventricle (RV), myocardium (MYO), and left ventricle (LV).

Dataset reference: https://ieeexplore.ieee.org/document/8360453

The ACDC folder contains the implementation of our proposed approach and the state-of-the-art models used for comparative experiments.

2. ImageCAS Dataset

The ImageCAS dataset consists of 1,000 three-dimensional Coronary Computed Tomography Angiography (CCTA) images collected at Guangdong Provincial People's Hospital between 2012 and 2018 using a Siemens 128-slice CT scanner. It includes 414 female and 586 male patients and provides annotations for coronary artery segmentation.

Dataset reference: https://www.sciencedirect.com/science/article/abs/pii/S0895611123001052

The ImageCAS folder contains the implementation of our proposed approach and the state-of-the-art models used for comparative experiments.
