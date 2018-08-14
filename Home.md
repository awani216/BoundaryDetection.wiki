# Show Segmentation
### Introduction
Currently, a large collection of video archives available online are unusable because of sheer
bulk and no organizational structure. An effective way to tackle it will be by building a proper
Show Segmentation Module. Show Segmentation aims at separating different show segments
in a video by detecting show boundaries. Achieving successful implementation of show
segmentation will help us organize the video archives in a proper manner and make information
retrieval much easier.
### Dataset Description
It’s a large collection of video recordings of news channels from 90’s to 2006, each .mp4 file is 8
hours long. There are 13874 .mp4 files. Videos were recorded in different recorders according
to a specific schedule. Videos are classified as V1, V2, V3,.......,V15. Each V-type video is from
some specific schedule.

A sample of the dataset can be found here: [Sample Dataset](http://vrnewsscape.ucla.edu/dropbox/Segmentation/).

There are a few videos that are manually annotated in the following format: [Sample Manual Annotation](https://docs.google.com/spreadsheets/d/1wzhfw2oe3KVZ2jtioEfnfiIeD719iCB_eEmexgj74ww/edit#gid=0).

These manual annotations helped in the data collection part.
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
The working procedure can be divided into two parts:
1. Dataset Collection\
We stick to starting frames of any show for identifying the show boundary. For this, we are required to prepare the dataset of the starting frames of different shows. The dataset must be prepared according to the V type.
2. Show Segmentation\
For any video, we first classify its audio into music and speech segments. We then filter out the commercials intervals from the obtained segments. We then check for the presence of logo into music interval. If we found a logo, we mark it as a boundary and jump to the end of the show looking for another perspective boundary.



### Future Scope
1. Audio Analysis: The module for the proper speech and music detection is finished. One can use them to collect the dataset of theme music. Then one can identify the show boundary by retrieving the theme music with the help of vitrivr.

2. Text Analysis: The model for the bag of words is complete. It only requires a proper dataset of words that can accompany a boundary.

### Todo
1. Commercial Classification correction
2. Frames dataset collection for different V-type.
