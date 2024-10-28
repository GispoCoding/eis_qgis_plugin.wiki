# Overview

The Mineral system proxies page is included in EIS Wizard to implement a Mineral systems approach for mineral exploration in EIS QGIS Plugin. You can utilize the collected information about mineral system proxies to prepare data for modelling in a knowledge-driven fashion.

How you decide which proxies you prepare will likely be a combination of different factors: The importance of the proxy, what data you have available and which proxies you assume will be the most important for your specific study. Currently, only IOCG mineral system has been implemented by EIS project members and is shipped with the plugin. If you want to extend the given IOCG mineral system with additional proxies or create a completely new mineral system for your needs, it is possible through _custom mineral systems and custom proxies_.

# Structure and workflow

## Proxies view

The Mineral system proxies view is the first page you see when you open EIS Wizard. The view helps you to prepare data for modeling based on a mineral system and relevant proxies. 

First, select the mineral system at the top of the view (1). The default options are
- *IOCG*
- *Li-Pegmatites* (planned but not implemented yet)
- *Co-VMS* (planned but not implemented yet)

After selecting a mineral system, choose the scale of the study area (2), as relevancy of proxies vary by study scale. Changing the scale updates the importance of each available proxy represented by the color of the "*" (asterisk) symbol before each proxy name. Red marks high importance, orange moderate importance and green low importance. The available scales are
- *Regional*
- *Camp*
- *Deposit*

Below the *Mineral system* and *Study scale* drop-down menus there is a list of proxies for the selected system, divided into tabs for each mineral system component (3) which are
- *Source*
- *Active/structural pathways*
- *Depositional processes*
- *Mineralisation, remobilization, modification*.

![mineral_system_proxies](https://github.com/user-attachments/assets/eb7f3733-d900-4c20-8447-348bda6c7d8c)

## Proxy processing view

By pressing the *Process* button (4) on the right side of a proxy, the proxy view is changed to proxy processing view. There are currently 2 different workflows (both of them have their own pages) that are mapped to the proxies: 
- Compute distance to features
- Interpolate (optional) + Compute distance to anomaly

### Distance to features

Distance to features (also known as _Distance computation_ in EIS Processing) tool is used to compute distance to vector features such as points, lines or polygons.

First in the *Input* section, select the input vector layer (1) and optionally set the maximum distance (2) up to which the distances are computed. In the *Output* section, you can set a save path (3) for the output raster. If left empty, the output raster is a temporary layer which can be saved later (**Note that if you exit QGIS without saving the temporary layer, you will lose it!**). Before computing the distances you need to decide whether the pixel size and extent of the output raster (4) are set manually or computed from a base raster. Once the parameters are set, press *Run* to begin processing. If you want to cancel the computation, press *Cancel*. Once the computation has finished, the produced output raster is loaded as a layer in you QGIS project. You can return to the Proxies view by clicking the *Back* button.

![Proxy_distance_to_features](https://github.com/user-attachments/assets/4704badd-17db-4d4c-a5d8-f7cef1145a12)

### Distance to anomaly

Distance to anomaly is a workflow step that needs an input raster. If you have a vector dataset that you need to rasterize, you can interpolate it first before moving to the Distance to anomaly step.

In the *Input* section, select the input vector layer (1) and attribute (2) on which you want to perform interpolation. Then, in the *Method settings* section, select either of the two interpolation methods (3), inverse distance weighting (IDW) and kriging, and set the parameters (4) or use the default ones. 

![Proxy_interpolation](https://github.com/user-attachments/assets/87532bef-769d-4852-b56f-6755353b39e3)

Anomaly can be defined as values higher or lower than a threshold, when one threshold value is given. It is also possible to provide two threshold values, when anomaly is defined either as in-between or outside these values. 

If you started the workflow by interpolating, the input raster (1) will be your interpolation result raster automatically. In the *Method settings* section, you select the threshold criterion (2) and its value(s) (3). Additionally, you can select a maximum distance (4), similarly to [*Distance to features*](#distance-to-features).

![Proxy_distance_to_anomaly](https://github.com/user-attachments/assets/c10ab9e4-a1a4-4a17-bd9a-53c7ce82b1d3)
