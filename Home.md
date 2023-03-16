# Welcome to the SuperSegmentation-TouchedSoma wiki!
## Introduction
SuperSegmentation-TouchedSoma is a software for neural cell annotation, providing researchers with 3D TIFF image visualization capabilities and allowing researchers to manually annotate neural cell images based on their own experience.SuperSegmentation-TouchedSoma functionality includes loading TIFF 3D images and support for manual annotation. Train using a deep learning network such as UNet and save the model parameters. Load a pretrained network model for automatic labeling. View the annotation results in layers of the automatically annotated 3D images and support manual correction. Synthetic 3D training set images, and more

The detailed installation and usage instructions can be found in Wiki. For any questions, feedback and comments in the usage of SuperSegmentation-TouchedSoma, please contact the authors. (Github project collaborators' Email addresses are valid).
## How to Run SuperSegmentation-TouchedSoma
### prerequisite
1.Software requirements:pycharm2021,python3.9.12,The corresponding packages are Pytorch,pyqt5,numpy,scikit-image,tifffile,vtk,tqdm,opencv.

2.Hardware requirements:We recommend running on CPU Intel Core i5-8300H, memory 8 GB DDR4, graphics NVIDIA Geforce RTX 1060.
### Instructions for use
1.On the left is the Option parameter function setting panel, which is three modules of training, prediction and visualization, and the right artboard provides visual display and interactive functions.First click the Open Image button in the left Image Option function option bar to open the TIFF three-dimensional image, click Open Label to open the annotation file, and click Save Label to save the annotation information of each layer separately. Click Create orig or Create bin to synthesize a two-dimensional TIF into a three-dimensional TIF image.

![](https://github.com/artzers/SuperSegmentation-TouchedSoma/tree/main/Pictures/Option.png)

2.Below the Training toolbar, you can set the sample mean and sample variance, where the value of 35.00 is for demonstration only, please change it according to your needs. Orig Path and Lable Path select the original image path and the callout file path respectively, and Set Save Path sets the save path of the file. Click Train to start training the network. PyCharm will display the training situation synchronously. During training, select the Enable Visdom option to view the visual analysis of the training process in Visdom.

3.In the Prediction menu, you can first set the sample mean and sample variance, click the openImage button to select the original image of the prediction and click the "Open PTH" button, select the model data to be used, the network parameter model file extension is named pth, and choose to use CPU or GPU for prediction.The resulting prediction image will be in the /our/test folder.You can compare the predicted image with the original image in the Amira software and observe the prediction results.
## Note for Data
The three-dimensional image data used by this software has a depth of 64 in the z direction.If the data image TIF depth is not 64, It will cause problems in SuperSegmentation-TouchedSoma. 
## License
SuperSegmentation-TouchedSoma used Revised MIT LICENSE for academic research.
## Technique Help
[263699527@qq.com](mailto:263699527@qq.com)


