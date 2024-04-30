# **Design Doc**
***



## **Overview**

The tumor microenvironment (TME) plays an important role in tumor development and can influence outcomes by preventing or promoting effective immune responses against tumor cells. The tumor microenvironment includes an extracellular matrix, vasculature, stromal cells, and immune cells which can affect the growth and spread of a tumor. Of the immune cells in the TME, a majority are tumor-associated macrophages (TAM). Macrophages are frequently recruited to the tumor microenvironment and adopt a phenotype supportive of tumor growth through suppression of anti-tumor immune responses. However, TAMs are highly plastic and may adopt anti-inflammatory or inflammatory phenotypes that regulate the killing effect of T and KN cells on tumor cells. Growing evidence suggests that tumor development is heavily affected by dynamic changes in TAM phenotypes, and that defined subpopulations of macrophages are associated with tumor promotion.

Macrophages exhibit two polar states: M1 type and M2 type macrophages. M1 type macrophages can attract and activate immune cells, while M2 type can remove debris, help with injury repair, and promote angiogenesis and tumorigenesis. These M2 types are anti-inflammatory macrophages that support tumor development through the expression of cytokines that stimulate tumor cell proliferation and prevent an effective immune response against tumors. Most TAMs promote tumorigenesis, but treating M2 anti-inflammatory macrophages with vesicles derived from M1 types (macrophage engineered vesicles, MEV) could ‘re-polarize’ resident macrophages towards inflammatory phenotypes. Thus, targeting TAMs to re-polarize to M1 type may be an effective cancer treatment strategy that promotes tumor immunosuppression. However, such treatments rely on the ability of an MEV to localize repolarized macrophages to a tumor region.

Previous work has used machine learning approaches to model macrophage processes to define M1 and M2 polarization states (Ghosh et al., 2023), but there are few available tools that address the localization of cells to a tumor region. Here, we present four machine learning models that analyze metrics about the surrounding environment to predict the flow of migratory cells. We include a classification support vector machine (SVM), regression SVM, classification neural network (NN), and regression NN model to provide users with a tool to predict movement through an extracellular matrix.


Sources: 

Van Dalen, Floris J., Van Stevendaal MH, Fennemann FL, Verdoes M, Ilina O. Molecular Repolarisation of Tumour-Associated Macrophages. Molecules. 24.1 (2018):9 

Pan Yuen, Yu Y, Wang X, Zhang T. Tumor-associated macrophages in tumor immunity. Frontiers in Immunology. 11 (2020): 583084.

## **Context**

We have data from the PKH lab that can be used to run stimulations to see how well MEV's can localize repolarized macrophages to a tumor region. We can run data stimulation in which we take the large amount of data and use to it to mimic real world scenarios. However, data stimulation is very costly and so, we would like to create an approach that is budget friendly. This can be done through a machine learning approach to predict the overlap of macrophages in the tumor region. This project is meant to create a machine learning model in python to be used to analyze the data and determine the effectiveness of MEV by training and testing a sample dataset.


## **Goals**

- Incorporate machine learning techniques to predict the localization of inflammatory (M1) macrophages to tumor regions
- Divide data using training and test sets
- Provide code or Jupyter notebook and documentation for the machine learning techniques used. 
- Build a wrapper script to run code efficiently 


## **Non - Goals**

- Don’t worry about the first two columns of the diffusion_example_2d file (id, job_id)


## **Proposed Solution**


### Dataset 

<img width="717" alt="Screenshot 2024-04-30 at 11 54 46 AM" src="https://github.com/Mpatel41/PKH_Neural_Network/assets/94924921/0b6c1f43-fbef-4a85-b1b9-7b2c9a39478f">


The Dataset contains features as indicated below. The input feature will be Incrad, Minsep, Crowder Potential, Phi [s]lot, and Phi Membrane with the output being toflux_A_1000. 

a. Job Id – Index Number for each Sample (not included in input features) 

b. Incrad - radius of each inclusion/crowder

c. Minsep - minimum separation between crowders  

d. Crowder potential - electric potential on the surfaces of each crowder

e. Phi [s]lot - this corresponds to the 'free volume fraction' in the channel, e.g. the pct area within the channel that is not occluded by crowders. 

f. Phi membrane - same concept as phi slot, though the channel walls are included as part of the are (phi_membrane<=phi_slot)

g. Deff membrane – Effective Diffusion constant which refers to how mobile macrophage cells are in our model. It is roughly proportional to the rate of infiltration of the immune cells into a tumor region. (Previously was the output, however due to the lopsided histogram distribution, this column was not used) 

h. toflux_A_1000 - flow of migrating cells (probability density flux, labeled A) across the outline of a tumor (labeled 1000). 

-------------------------------------------------------------------------------------------------------------------------
### Workflow 


In this Neural Network project we are seeking to create a model that will predict the localization of inflammatory (M1) macrophages to tumor regions


<img width="842" alt="Screenshot 2024-03-25 at 11 53 45 AM" src="https://github.com/Mpatel41/PKH_Neural_Network/assets/94924921/670877ae-d347-48af-8e70-ff48051110d6">


1. The Dataset was manipulated to get rid of the unwanted columns (Index, Job Index, Deff Membrane) to make the dataset to be used for regression models. For the classification model, the labels were added to the dataset column toflux_A_1000 (0 if to flux_A_1000 < 0 and 1 if to flux_A_1000 > 0). 

2. Next, both datasets will be split into 80% training and 20% testing using scikit-learn package. 

2. Following the split, the model will be trained using a neural network (multi-layer perceptron neural network), and SVM model to predict the localization of inflammatory (M1) macrophages to tumor regions using scikit - learn and tensor flow packages. 

3. Once the model is trained, we will perform k-fold cross validation to select parameters that result in the best predictive performance. Different hyper parameters will be tested to get the performance of the model   

4. With the best hyper parameters selected, we will test the model using those parameters in the 20% held-out set. 

5. To evaluate the results of the model, we will calculate F1 scores and Accuracy for the classification models and Mean-Squared Error (MSE) for regression models to see how well the model performs in predicting the localization of inflammatory (M1) macrophages to tumor regions

## **Milestones**

Milestones 


| Week | Day | Notable Dates | Fiore | Kayla | Mansi | Tessa |
| --- | --- | --- | --- | --- | --- | --- | 
| Week 1 | March 13th | Design Doc Due | Milestones + PPT1 (Context) | Milestones + PPT1 (Dataset) | Milestones + PPT1 (Methods) | Milestones + PPT1 (Introduction) | 
| Week 1 | March 18th | --- | Continue PPT | Continue PPT | Continue PPT | Continue PPT | 
| Week 2 | March 20th | Group Presentation | Present + incorporate feedback to context | Present + incorporate feedback to goals/non-goals | Present + incorporate feedback to proposed solutions | Present + incorporate feedback to overview |
| Week 2 | March 25th | --- | Fit and Scale the Data + Data Visualization + Set threshold  | Split datasets into training and test data + Data Visualization + Set threshold | Neural Network Model (Classification) + Set threshold | Preprocess data + import as CSV + Set threshold | 
| Week 3 | March 27th | Repo Check #1 | SVM Algorithm (Classification) + Test code + Powerpoint | SVM Algorithm (Classification) + Test code + Powerpoint #1 | Neural Network Model (Regression) + Test Code + Powerpoint #1 | Neural Network Model (Regression) + Test Code + Powerpoint #1 | 
| Week 3 | April 1st | --- | Easter Break | Easter Break | Easter Break | Easter Break | 
| Week 4 | April 3rd | 5 minute Progress Presentation | Present | Present | Present | Present | 
| Week 4 | April 8th | --- | Update GitHub with Dependencies | SVM Regression Cross Validation | SVM + NNR Cross Validation | NN Classification Cross Validation | 
| Week 5 | April 10th | Repo Check #2 | Update GitHub + App Note + Presentation #2 | App Note + Presentation #2 | App Note + Presentation #2 | App Note + Presentation #2 | 
| Week 5 | April 15th | 5 min Progress Presentation | Present + Final Presentation | Present + Final Presentation | Present + Final Presentation | Present + Final Presentation | 
| Week 6 | April 17th | Rough Draft App Note & Repo Check #3 | Test model individually + Final Slides + Update Github (Dependencies) | Test model individually + Final Slides + Update Github (Output) | Test model individually + Final Slides + Update Github (Instructions) | Test model individually + Final Slides + Update Github (Introduction) | 
| Week 7 | April 24rd | Final Presentation | Present | Present | Present | Present | 



