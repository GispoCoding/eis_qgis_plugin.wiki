## Overview

The *Modeling* view has tools for generating predictive models using multiple explanatory data sets and optionally observations, depending on the modeling method. Currently, five methods are implemented for classification and regression: Logistic regression, Random forests, Gradient boosting, Multilayer perceptrons, and Fuzzy logic. The method can be chosen in the top of the window (1).

Modeling view has four tabs (2): [*Data preparation*](#data-preparation), [*Training*](#training), [*Testing*](#testing) and [*Application*](#application).

![Modeling](https://github.com/user-attachments/assets/9a61ce41-198c-46a0-a265-17d76adfc3a0)

## Data preparation

The *Data preparation* tab offers tools for data processing methods that are commonly needed for transforming the proxy data to a form suitable for modeling. *Raster preparation* tools (1) are used to unify raster gridding and coordinate system, *Data transformations* (2) are used to transform data values to a form that can be optimally handled by the specific modeling method. *CoDa transforms* tools (3) are used for compositional data (such as geochemical concentrations). Additional tools that do not fall into these categories may be included later in the *Other* section (4).

To use any of the data processing tools, simply press the corresponding *Open* button and a new window will pop up. Note, that as these tools are implemented as QGIS processing algorithms, they can be accessed directly from the processing toolbox as well.

![Modeling_data_preparation](https://github.com/user-attachments/assets/25689b8b-3de5-4c97-bf7a-d39734c380d0)

### Tools

Each tool will open a separate window. On the top of such window, there are two tabs (1), *Parameters* and *Log*. The *Parameters* tab is for setting the parameters for the tool while the *Log* tab is for textual output of the algorithm. In the window on the right, there is a text box describing the algorithm (2). After setting the parameters, you can run the tool simply by pressing *Run*. To cancel executing the algorithm, press *Cancel*. To return to the *Data preparation* view, press *Close*.

![Modeling_processing_algo_example](https://github.com/user-attachments/assets/9789bd12-1977-4ccb-9082-480b4f3e5741)

## Training 

In the *Training* tab, you can train the previously selected machine learning model. The following instructions apply to all models except [*Fuzzy Overlay*](#fuzzy-overlay). First, on top of the tab (1), the model is given a name and a save path. Then, in the *Evidence data* section (2), layers used as input data are set. You can use more than one layer: simply add or delete layers by pressing the ![plus_button](https://github.com/user-attachments/assets/0f4ed408-718e-45f2-ad96-250821a1aecf) and ![minus_button](https://github.com/user-attachments/assets/b8747ccd-ef3b-4f6c-881d-69d125c95ebf) buttons. When you have selected all the evidence data, either set tags for the layers manually, e.g. "Magnetic", "Electromagnetic", "Distance to structures" etc., or press the *Generate tags*. Tags are used for matching the proxies in the correct order when applying the model to a new dataset. This means that the proxies in the new data set can be in a different order, and they are automatically matched using the tags. 

Before setting the model parameters, you need to choose a layer acting as classification labels or regression targets. The *Labels* input parameter (3) refers to locations of known occurrences of the modeled quantity. The locations are used to generate training data for supervised modeling methods.

In the *Model parameters* section (4), you can set various parameters depending on the selected model. You can leave most of them as is, but some are obligatory (e.g. *Neurons* in MLPs). QGIS will notify you if you leave such fields empty.

In the *Validation settings* section (5), you can select a validation method: for each model, there is a basic train-test data split available, but for most, some cross validation (CV) methods can be used as well. You can also disable validation by setting *Validation method* as None (with the exception of the MLPs where test-train split is complementary).

To start a training process, simply press *Start training* below. The *Training log* below the button will fill with information about the training as it goes on and show possible error messages. To stop the training process, press *Cancel*. To reset *Model parameters* and *Validation settings*, press *Reset*.

![Modeling_training](https://github.com/user-attachments/assets/9cfd5d79-d10c-4bcd-93b3-7ac228100681)

### Fuzzy overlay

If you selected *Fuzzy overlay* as model type, the layout of the tabs will look slightly different. First off, there are only three tabs: *Data preparation* (same as before), *Fuzzy memberships*, and *Fuzzy overlay*.

![Modeling_fuzzy_overlay_tabs](https://github.com/user-attachments/assets/96ac6741-9bfa-47c8-b66c-ac2a29ba491c)

In the *Fuzzy memberships* tab, first you select the input raster and (optionally) set a save path for the output raster (1). Then, in the *Membership type* dropdown menu, you must select which membership type you wish to compute. In the *Parameters* section (3), can set the parameters or use the default ones. You can preview the result using the *Preview* button, and to generate the output raster, press *Run*. By pressing *Reset*, you can reset the parameters to default values.

![Modeling_fuzzy_memberships](https://github.com/user-attachments/assets/0e1eeedb-fe7c-4d8e-baa5-7b3ba065dae7)

In the *Fuzzy overlay* tab, you can compute the fuzzy overlay of two or more rasters. You can add and delete rasters using the ![plus_button](https://github.com/user-attachments/assets/1e4d304e-e08f-4aaf-91fe-e6f58b4a8775) and ![minus_button](https://github.com/user-attachments/assets/01238277-40ff-4e72-9eb1-89848afcc9bb) buttons. First you select the inputs in the *Rasters to overlay* section (1). Note, that the inputs needs to be in range [0, 1]. Then, (optionally) set a save path to the output raster. In the *Fuzzy method* section, you select a suitable Fuzzy overlay method and press *Run*. The output will appear in your QGIS project.

When a machine learning model is trained, information about it is saved to the QGIS project file by a class called ModelManager. Essentially, there is a minimal model database in the project file that makes it possible to test, apply and inspect previously trained models in separate sessions (so after QGIS is closed). 

![Modeling_fuzzy_overlay](https://github.com/user-attachments/assets/061f2654-c8e1-4fdd-b7c1-d0168073a96c)

## Testing
In the *Testing* tab, you can evaluate the previously trained model. In the first section (1), there are fields for selecting the trained model and setting save paths for the outputs. If you have previously trained a model, the first two fields (*Model instance name* and *Model file*) are filled automatically. If you have trained multiple models, remember to select the one you wish to test. After (optionally) setting save paths for the output rasters, move on to the *Evidence data* section (2). 

Next, you must select the input data for testing the model. Set the evidence data layers so that the order matches the tags. Once the data is set, a classification threshold (3) and labels (4) are set. Before testing the model, select which metrics you wish to be computed. Perform model testing by pressing *Run*. The results and other information about the execution are printed in the field below. With *Reset* button, you can change parameters (3) and metrics (5) back to defaults. You can stop the testing using the *Cancel* button.

![Modeling_testing](https://github.com/user-attachments/assets/8f5cb1cd-c893-4fbd-9eda-3da65a760497)


## Application
In *Application* tab, you can apply your trained and tested model on new, unseen data. The structure of the *Application* tab is very similar to the *Testing* tab: First, select your trained model and (optionally) set the output save paths (1). Then, select the data (2) which you wish to make predictions about. Set classification threshold (3) or use the default value and press *Run* to apply the trained model to the data. Again, the results and information about the execution are printed in the field below.

![Modeling_application](https://github.com/user-attachments/assets/c131ca16-2294-44a7-9aac-c5502c0755cf)
