## Overview

The *Modeling* view has tools for generating predictive models using multiple explanatory data sets and optionally observations, depending on the modeling method. Currently, five methods are implemented for classification and regression: Logistic regression, Random forests, Gradient boosting, Multilayer perceptrons, and Fuzzy logic. The method can be chosen in the top of the window (1).

Modeling view has four tabs (2): *Data preparation*, *Training*, *Testing* and *Application*.

![Modeling](https://github.com/user-attachments/assets/9a61ce41-198c-46a0-a265-17d76adfc3a0)

## Data preparation

The *Data preparation* tab offers tools for data processing methods that are commonly needed for transforming the proxy data to a form suitable for modeling. *Raster preparation* tools (1) are used to unify raster gridding and coordinate system, *Data transformations* (2) are used to transform data values to a form that can be optimally handled by the specific modeling method. *CoDa transforms* tools (3) are used for compositional data (such as geochemical concentrations). Additional tools may be included later in *Other* section (4).

To use any of the data processing tools, simply press *Open* button and a new window will open. Note, that as these tools are implemented as QGIS processing algorithms, they can be accessed directly from the processing toolbox as well.

![Modeling_data_preparation](https://github.com/user-attachments/assets/25689b8b-3de5-4c97-bf7a-d39734c380d0)

### Tools/processing algorithms

Each tool will open a separate window. On the top of such window, there are two tabs (1), *Parameters* and *Log*. The *Parameters* tab is for setting the parameters for the tool/processing algorithm while the *Log* tab is for the (text) output of the algorithm. In the window on the right, there is a text box describing the algorithm (2). After setting the parameters, you can run the tool simply by pressing *Run*. To cancel executing the algorithm, press *Cancel*. To return to the *Data preparation* view, press *Close*.

![Modeling_processing_algo_example](https://github.com/user-attachments/assets/9789bd12-1977-4ccb-9082-480b4f3e5741)

## Training 
