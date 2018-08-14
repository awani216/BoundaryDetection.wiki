# Show Segmentation
### Introduction
Currently, a large collection of video archives available online are unusable because of sheer
bulk and no organizational structure. An effective way to tackle it will be by building a proper
Show Segmentation Module. Show Segmentation aims at separating different show segments
in a video by detecting show boundaries. Achieving successful implementation of show
segmentation will help us organize the video archives in a proper manner and make information
retrieval much easier.
### Dependencies
To install all the dependencies required, execute the following commands:
```
cd BoundaryDetection/codes                                                                               
python3 linux_installation.sh
```
This will install all the dependencies.

### Methods Employed
1. [Audio Analysis](https://github.com/awani216/BoundaryDetection/wiki/Audio-Analysis)
2. [Visual Analysis](https://github.com/awani216/BoundaryDetection/wiki/Visual-Analysis)
3. [Textual Analysis](https://github.com/awani216/BoundaryDetection/wiki/Textual-Analysis)
### Working Procedure

### Future Scope
1. Audio Analysis: The module for the proper speech and music detection is finished. One can use them to collect the dataset of theme music. Then one can identify the show boundary by retriving the theme mucic with the help of vitrivr.

2. Text Analysis: The model for bag of words is complete. It only requires a proper dataset of words that can accomapny a boundary.
