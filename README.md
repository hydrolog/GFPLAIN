# BRPLAIN

BRPLAIN is an adaption of the algorithm GFPLAIN (Nardi et al. (2006, 2018) to the brazilian territory. The main data sources
and modification to the original methodology are explained here.

BRPLAIN - National FloodPLAIN mapping in Brazil using a geomorphic algorithm

## Getting Started

This short README document will get you started in applying the geomorphic FloodPLAIN mapping algorithm BRPLAIN. 

### Prerequisites

The BRPLAIN v1.0 is built as a pipeline of geoprocessing operations prepared to run within a GIS multiplatform 
tool. The core of tool can be executed in a single computer, a cloud tenant or a cluster, depending on the 
choosen deployment approach. 

As in the GFPLAIN 1.0, a ESRI toolbox is also provided for providing an easy-to-use interface to run the BRPLAIN model.
Nevertheless, the tools were extended to be be easily executed in other opensource enviroments, as GRASS and QGIS.

## Description and Instructions

BRPLAIN is based on three phyton scripts:
1) 01-HYDROBASE.py that is the first preprocessing tool that takes as an input the Digital Elevation Model (DEM) and produce:
- the filled DEM (raster grid)
- the flow direction (raster grid)
- the flow accumulation (drainage area) (raster grid)
- the stream network (raster grid and vector shapefile)

2) 02-BRPLAIN_PREPROCESSING.py that produces further supporting files for running the core GFPLAIN tool

3) BRPLAIN.py that is the core geomorphic floodplain algorithm producing the floodplain raster layer

## References
- 2006, Nardi F., Vivoni E.R., Grimaldi S., Testing Floodplain Width Scaling Using A Hydrogeomorphic Delineation Method, Water Resources Research, 42, W09409.
- 2007, Grimaldi S., Nardi F., Di Benedetto F., Istanbulluoglu E., Bras R.L. A physically-based method for removing pits in digital elevation models, Advances in Water Resources, 30,  2151–2158. 
- 2008, Nardi F., Grimaldi S., Petroselli A., Santini M., Vivoni E.R. Hydrogeomorphic properties of simulated drainage patterns using DEMs: the flat area issue, Hydrological Sciences Journal 53(6). 
- 2013, Nardi F., Biscarini C., Di Francesco S., Manciola P. Ubertini L., Comparing a large scale DEM-based floodplain delineation algorithm with standard flood maps: the Tiber river basin case study, Journal of Irrigation and 
