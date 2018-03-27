# QC PT Parser for Siemens Biograph QC files
## Abstract
This module analyses the QC XML files of Siemens Biograph scanners, packed in a dicom file.

## Status
Released.

## Dependencies
### system
None

### pip
* xml
* pydicom

## Acquisition protocol
<FIXME!>

## Selector

### input data
The analysis module expects a dicom_series.

### config
A config.json files for analysis at dicom_series level is provided. 

The config describes 1 different actions for the module:

* **parse** Extracts the information from the embedded xml file. The tag used for the embedding is supplied by the parameter "user_private_tag".

### meta
<FIXME!>

### rules
<FIXME!>

## Analysis
<FIXME!>

## Results
<FIXME!>

