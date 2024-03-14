# **Design Doc**
***



## **Overview**

The microenvironment plays an important role in tumor development and can influence outcomes. The tumor microenvironment includes an extracellular matrix, stromal cells, and immune cells which can affect the growth and spread of a tumor through immunosuppression or an anti-inflammatory response. Macrophages are frequently recruited to the tumor microenvironment and adopt a phenotype supportive of tumor growth. However, tumor-associated macrophages (TAM) are highly plastic and may adopt an anti-inflammatory or inflammatory phenotype that regulates the killing effect of T and KN cells on tumor cells. Macrophages exhibit two polar states: M1 type and M2 type macrophages. M1 type macrophages can attract and activate immune cells, while M2 type can remove debris, help with injury repair, and promote angiogenesis and tumorigenesis. These are anti-inflammatory macrophages that support tumor development through the expression of cytokines that stimulate tumor cell proliferation and prevent an effective immune response against tumors. Most TAMs promote tumorigenesis. Targeting TAMs to re-polarize to M1 type may be an effective cancer treatment strategy that promotes tumor immunosuppression. 

Sources: https://www.mdpi.com/1420-3049/24/1/9
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7751482/#:~:text=Tumor%2Dassociated%20macrophages%20(TAMs)%20are%20macrophages%20that%20participate%20in,and%20drug%20resistance%20(5).

## **Context**

We want to know how well an MEV can ‘localize’ repolarized macrophages to a tumor region by looking at the data. A machine learning model could be used to predict overlap of macrophages in tumor regions. This project is meant to create that machine learning model in python to be used to analyze the data and determine the effectiveness of MEV.


## **Goals**

- Incorporate machine learning techniques to predict the overlap of inflammatory macrophages (M1) with a tumor region.
- Divide data using training and test sets
- Provide code or Jupyter notebook for the machine learning techniques used. 
- Document data and steps used.
- Use these input features from the data: MEV Placement, size, tumor placement, size, macrophage migration rates, etc.


## **Non - Goals**

- Don’t worry about the first two columns of the diffusion_example_2d file

## **Proposed Solution**

In this Neural Network project we are seeking to create a model that will predict the overlap of M1 macrophage with a tumor region. 

<img width="397" alt="Screenshot 2024-03-13 at 3 22 05 PM" src="https://github.com/Mpatel41/PKH_Neural_Network/assets/94924921/208c10e1-f0e7-4195-a958-8d46c8d64ed7">
 
Following the flowchart chart for this project, we will first decide on the input features of the dataset to be used in the model and preprocess data if required. The Dataset contains features as indicated below. The input feature will be Minsep with the output being Deff membrane. 
 
MEV Dataset Features 

a. Job Id – Index Number for each Sample (not included in input features) 

b. Incrad -??? (not included in input features) 

c. Minsep -??? (the only input feature for now) 

d. Crowder potential -???

e. Phi lot -???

f. Phi membrane -???

g. Deff membrane – Output

 
1. Once the dataset is preprocessed, the dataset will be split into 80% training and 20% testing. 

2. Following the split, the model will be trained using a neural network (multi-layer perceptron neural network) to predict the M1 tumor overlap using scikit - learn and tensor flow packages. 

3. Once the model is trained, we will perform k-fold cross validation to select parameters that result in the best predictive performance. Hyperparameters that will be tested will be the number of layers and learning rate using the grid search method. The tested values used for learning rate will be (0.1,0.01,0.001) and the number of layers will vary from 1-4. 

4. Next, once we have the best hyper-parameters, we will test the model using those parameters in the 20% held-out set. 

5. To evaluate the results of the model, we will calculate F1 scores and see how well the model performs in predicting the M1 tumor overlap. 


## **Milestones**

The Milestones will be updated periodically as the tasks are divided to be more individualized 


<img width="397" alt="Screenshot 2024-03-13 at 3 22 47 PM" src="https://github.com/Mpatel41/PKH_Neural_Network/assets/94924921/8c70dec4-7c84-4f5d-92a1-bc8a90de2490">

