
# Overview

The Mineral system proxies page is included in EIS Wizard to implement a Mineral systems approach for mineral exploration in EIS QGIS Plugin. You can utilize the collected information about mineral system proxies to prepare data for modelling in a knowledge-driven fashion.

How you decide which proxies you prepare will likely be a combination of different factors: The importance of the proxy, what data you have available and which proxies you assume will be the most important for your specific study. Those that decide to use the *Custom* mineral system will rely on their own knowledge of the relevant proxies but can still take advantage of the proxy list representation we have created.

Often an mineral prospectivity mapping (MPM) workflow is iterative, and when already modeling, you might decide you have too few proxy datasets prepared and come back to prepare more proxies. Because of this, EIS Wizard is designed to make it easy to jump back and forth between the steps by not restricting the user to linear, tunnel-like workflow.

# Structure and workflow

## Proxies view

The Mineral system proxies view is the first page that should open once you start the EIS Wizard. The view
helps you to select and generate data for modeling the occurrence of a certain type of mineral system. 

First, select the mineral system at the top of the view (1). The options are
- *IOCG*
- *Li-Pegmatites*
- *Co-VMS*
- *Custom*

After selecting the mineral system, choose the scale of the study area (2), as different proxies are important at different scales. Changing the scale updates the importance of each available proxy represented by the color of the "*" (asterisk) symbol before each proxy name. Red marks high importance, orange moderate importance and green low importance. The available scales are
- *Regional*
- *Camp*
- *Deposit*

Below the *Mineral system* and *Study scale* drowdown menus there is a list of proxies, divided into tabs for each mineral system critical component (3) which are
- *Source*
- *Active/structural pathways*
- *Depositional processes*
- *Mineralisation, remobilization, modification*.

![mineral_system_proxies](https://github.com/user-attachments/assets/eb7f3733-d900-4c20-8447-348bda6c7d8c)

## Proxy processing view

By pressing the *Process* button (4) on the right side of a proxy, a new page opens for
processing your input data. There are currently 2 different workflows (both of them have their own pages) that are mapped to the proxies: 
- Compute distance to features
- Interpolate + Compute distance to anomaly

### Distance to features

Distance to features tool is used to compute distance to points, lines or polygons. By selecting only part of the features in the data set using an expression in the Selection parameter distance to, e.g., anomalous points can be computed. 

First in the *Input* section, select the input vector layer (1) and (optionally) set the maximum distance (2) up to which the distances are computed. In the *Output* section, you can set a save path (3) for the output raster. If left empty, the output raster is a temporary layer which can be saved later. Note, that if you exit QGIS without saving the temporary layer, you will lose it! Before computing the distances, you need to decide whether the pixel size and extent of the output raster (4) is set manually or computed from a base raster. Once the parameters are set, simply press *Run* to begin. If you want to cancel the computation, press *Cancel*. Once the computation is complete, the produced output raster appears in you QGIS project. You can return to the Proxies view pressing *Back* button.

![Proxy_distance_to_features](https://github.com/user-attachments/assets/4704badd-17db-4d4c-a5d8-f7cef1145a12)

### Distance to anomaly

In case of computing distance to anomalous raster values, the raster is optionally generated first using the *Interpolation* view. 

First, in the *Input* section, select the input vector layer (1) and attribute (2) on which you want to perform interpolation. Then, in the *Method settings* section, select either of the two interpolation methods (3), inverse distance weighting (IDW) and kriging, and set the parameters (4) or use the default ones. In the *Output* section, you can set a save path (5) and determine the pixel size and extent of the output raster (6), just like previously. Once you press *Run*, the interpolation begins, and after its completion, the output raster appears in the QGIS project. Using the *Next* button, you can then proceed to the next step, *Distance to anomaly*. You can also return to the Proxies view using the *Back* button.

![Proxy_interpolation](https://github.com/user-attachments/assets/87532bef-769d-4852-b56f-6755353b39e3)

Anomaly can be defined as values higher or lower than a threshold, when one threshold value is given. It is also possible to provide two threshold values, when anomaly is defined either as in-between or outside these values. 

First, select the input raster (1), which, in case you didn't skip the previous step, is the interpolation raster. Then, in the *Method settings* section, you select the threshold criterion (2) and its value(s) (3). Additionally, you can select a maximum distance (4), similarly to [*Distance to features*](#distance-to-features). Finally, you can set a save path (5) for the output raster and hit *Run* to begin the computation. Once it is complete, the output appears in your QGIS project and you can return to the Proxies view by pressing *Finish*.

![Proxy_distance_to_anomaly](https://github.com/user-attachments/assets/c10ab9e4-a1a4-4a17-bd9a-53c7ce82b1d3)
