# **Design Doc**
***



## **Overview**

The tumor microenvironment (TME) plays an important role in tumor development and can influence outcomes by preventing or promoting effective immune responses against tumor cells. The tumor microenvironment includes an extracellular matrix, vasculature, stromal cells, and immune cells which can affect the growth and spread of a tumor. Of the immune cells in the TME, a majority are tumor-associated macrophages (TAM). Macrophages are frequently recruited to the tumor microenvironment and adopt a phenotype supportive of tumor growth through suppression of anti-tumor immune responses. However, TAMs are highly plastic and may adopt anti-inflammatory or inflammatory phenotypes that regulate the killing effect of T and KN cells on tumor cells. Growing evidence suggests that tumor development is heavily affected by dynamic changes in TAM phenotypes, and that defined subpopulations of macrophages are associated with tumor promotion.

Macrophages exhibit two polar states: M1 type and M2 type macrophages. M1 type macrophages can attract and activate immune cells, while M2 type can remove debris, help with injury repair, and promote angiogenesis and tumorigenesis. These M2 types are anti-inflammatory macrophages that support tumor development through the expression of cytokines that stimulate tumor cell proliferation and prevent an effective immune response against tumors. Most TAMs promote tumorigenesis, but treating M2 anti-inflammatory macrophages with vesicles derived from M1 types (macrophage engineered vesicles, MEV) could ‘re-polarize’ resident macrophages towards inflammatory phenotypes. Thus, targeting TAMs to re-polarize to M1 type may be an effective cancer treatment strategy that promotes tumor immunosuppression. However, such treatments rely on the ability of an MEV to localize repolarized macrophages to a tumor region.

Previous work has used machine learning to model macrophage processes to define M1 and M2 polarization states, but there are few available tools that address the efficacy of repolarization. This project aims to develop a machine learning model to predict the overlap of inflammatory macrophages with a tumor region.

Sources: 

Van Dalen, Floris J., Van Stevendaal MH, Fennemann FL, Verdoes M, Ilina O. Molecular Repolarisation of Tumour-Associated Macrophages. Molecules. 24.1 (2018):9 

Pan Yuen, Yu Y, Wang X, Zhang T. Tumor-associated macrophages in tumor immunity. Frontiers in Immunology. 11 (2020): 583084.

## **Context**

We have data from the PKH lab that can be used to run stimulations to see how well MEV's can localize repolarized macrophages to a tumor region. We can run data stimulation in which we take the large amount of data and use to it to mimic real world scenarios. However, data stimulation is very costly and so, we would like to create an approach that is budget friendly. This can be done through a machine learning approach to predict the overlap of macrophages in the tumor region. This project is meant to create a machine learning model in python to be used to analyze the data and determine the effectiveness of MEV by training and testing a sample dataset.


## **Goals**

- Incorporate machine learning techniques to predict the overlap of inflammatory macrophages (M1) with a tumor region.
- Divide data using training and test sets
- Provide code or Jupyter notebook and documentation for the machine learning techniques used. 
- Build a wrapper script to run code efficiently 


## **Non - Goals**

- Don’t worry about the first two columns of the diffusion_example_2d file (id, job_id)
- No need to preprocess the data  

## **Proposed Solution**

In this Neural Network project we are seeking to create a model that will predict the overlap of M1 macrophage with a tumor region. 

<img width="842" alt="Screenshot 2024-03-25 at 11 53 45 AM" src="https://github.com/Mpatel41/PKH_Neural_Network/assets/94924921/670877ae-d347-48af-8e70-ff48051110d6">


 
Following the flowchart chart for this project, we will first decide on the input features of the dataset to be used in the model and preprocess data if required. The Dataset contains features as indicated below. The input feature will be Incrad, Minsep, Crowder Potential, Phi lot, and Phi Membrane with the output being Deff membrane. 
 
MEV Dataset Features***

a. Job Id – Index Number for each Sample (not included in input features) 

b. Incrad -??? (not included in input features) 

c. Minsep -??? (the only input feature for now) 

d. Crowder potential -???

e. Phi lot -???

f. Phi membrane -???

g. Deff membrane – Effective Diffusion constant which refers to how mobile macrophage cells are in our model. It is roughly proportional to the rate of infiltration of the immune cells into a tumor region.

 
1. Next, the dataset will be split into 80% training and 20% testing using scikit-learn package. 

2. Following the split, the model will be trained using a neural network (multi-layer perceptron neural network), and SVM model to predict the M1 tumor overlap using scikit - learn and tensor flow packages. 

3. Once the model is trained, we will perform k-fold cross validation to select parameters that result in the best predictive performance. Hyperparameters that will be tested will be the number of layers and learning rate using the grid search method. The tested values used for learning rate will be (0.1,0.01,0.001) and the number of layers will vary from 1-4. The hyper parameters may vary and will be updated. 

4. Next, once we have the best hyper-parameters, we will test the model using those parameters in the 20% held-out set. 

5. To evaluate the results of the model, we will calculate F1 scores and see how well the model performs in predicting the M1 tumor overlap. 

## **Milestones**

Milestones 


| Week | Day | Notable Dates | Fiore | Kayla | Mansi | Tessa |
| --- | --- | --- | --- | --- | --- | --- | 
| Week 1 | March 13th | Design Doc Due | Milestones + PPT1 (Context) | Milestones + PPT1 (Dataset) | Milestones + PPT1 (Methods) | Milestones + PPT1 (Introduction) | 
| Week 1 | March 18th | --- | Continue PPT | Continue PPT | Continue PPT | Continue PPT | 
| Week 2 | March 20th | Group Presentation | Present + incorporate feedback to context | Present + incorporate feedback to goals/non-goals | Present + incorporate feedback to proposed solutions | Present + incorporate feedback to overview | 




