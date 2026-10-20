Welcome to the BOBSAT-1 wiki!

This wiki will serve as a quick reference for all of the technical artifacts that this project produces. It will also link to the relevant final deliverables in the box, where necessary. 

# Repository Structure
This is how the files are laid out in the repository. 
## simulations
This folder hosts each of the different software that we use for simulation, and a folder for analyses that use multiple simulations. Each of these software folders will have subfolders corresponding to a single analysis we conduct. 
### Basilisk
This folder contains the jupyter notebook / python script / Vizard visualization files involved in using Basilisk. 
### MATLAB
This folder contains the MATLAB analyses, including Simulink models that we make. 
### Mission Science Software
This folder contains the jupyter notebooks used to do some machine learning and signal processing work for the mission science. 
### Ansys STK
This folder contains the STK orbital simulations we've done.
### ArcGIS and FreeFlyer
This folder contains the ArcGIS files we've created. 
### SolidWorks
This folder contains the CAD models for the display model, the prospective test models, and the production model of the satellite. 
### Hyperscape Emulator
These are *only the inputs and outputs* to the simulations that we do with the Hyperscape emulator. 
### F Prime
This folder contains the F Prime files for messing around with flight software. 
### Multiple Softwares
This folder will have analyses that use multiple different softwares.

## data
This folder contains static (reference) data that are used by multiple simulations. This can include outputs from analyses that we conduct. The purpose of this folder is to reduce file duplication across the repository. 

## documentation
This folder hosts information about how to use the simulation software and what analyses we're performing. These folders should match those in the simulations folder. 
### Basilisk
TODO: move over demo examples, hackathon resources, and a resource overview
### MATLAB
TODO: move over demo examples and hackathon resources
### Mission Science Software
TODO: move over demo
### Ansys STK
TODO: move over hackathon resources. we also did work over the summer, so learning resources from that need to go here
### ArcGIS and FreeFlyer
TODO: I don't think we gathered any documentation for these here, nor will we necessarily use these again. but we should transfer docs for due diligence
### SolidWorks
TODO: move over demo examples and hackathon resources, and a comprehensive resource overview
### Hyperscape Emulator
TODO: we need to determine what documentation we can put here
### F Prime
TODO: move over demo examples, hackathon resources, and a resource overview

# Best Practices for Editing the Wiki
This is how to manage and update the pages of this wiki. TBD

# Housekeeping
These are what tasks we need to do to clean up the repository. 
* Move FPrime files into their own folder
* Move demos into documentation folder