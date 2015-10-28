This document is intended to be a roadmap for future cases of creating a new set of plots to run nearest neighbor matches against.

## What you need:
* a file containing point data for all conditions to be considered
  * IDB
  * FIA
  * etc...
* buffered polygon data representing the variants to be considered
* Treelist data of the conditions, including
  * age
  * TPA
  * \[fill in\]

## Steps:
### Create Condition-Variant Lookup CSV
* run an intersection query between the condition point-data and the buffered variant polygon data
* required columns:
  * Condition ID
  * Plot ID (?)
  * Latitude
  * Longitude
  * Variant ID
* Export as a CSV
* Tools to choose from:
  * ArcMap (works well)
  * QGIS
    * Couldn't get field calculation to work as expected
  * Spatialite

### Create Forest-Type/Previous-Nearest-Neighbor-Match Table
* Table including:
  * User ID
  * Forest Type ID
  * Existing NN match for the Forest Type
  * Variant
* Format as input for "Matt's Query" (please fill this in with link to script)

### Loop Through Existing Matches
* Current Nearest Neighbor matching code takes 1 Forest Type at a time.
* Wrap it in a loop to run once per each user-defined Forest Type
* Creates a list of "Growth Candidates"

### Collect Desired Growth Candidate Coverage By Variant
* Be sure that you pull enough candidates to represent each variant
* Inputs:
  * Condition-Variant Lookup CSV
  * Forest-Type/Previous-Nearest-Neighbor-Match Table

### Run candidates through GYB