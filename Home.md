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
to a specific schedule. Videos are classified as V1, V2, V3,......., V15. Each V-type video is from
some specific schedule.

A sample of the dataset can be found here: [Sample Dataset](http://vrnewsscape.ucla.edu/dropbox/Segmentation/).

There are a few videos that are manually annotated in the following format: [Sample Manual Annotation](https://docs.google.com/spreadsheets/d/1wzhfw2oe3KVZ2jtioEfnfiIeD719iCB_eEmexgj74ww/edit#gid=0).

These manual annotations helped in the data collection part.
### Dependencies
To install all the dependencies required, execute the following commands:
```
 git clone https://github.com/awani216/BoundaryDetection.git
 cd BoundaryDetection/codes
 ./linux_installation.sh
```
This will install all the dependencies.

### Working Procedure
The working procedure can be divided into two parts:

**1. Dataset Collection**\
We stick to starting frames of any show for identifying the show boundary. For this, we are required to prepare the dataset of the starting frames of different shows. The dataset must be prepared according to the V type. For this, first, the audio is divided into music and speech segments. Then the commercial intervals are removed. Corresponding to each music intervals frames are generated. From the frames generated one need to identify the boundary frames and name them in the required format. This process is repeated for 2-3 videos of same V type.

**2. Show Segmentation**\
For any video, we first classify its audio into music and speech segments. We then filter out the commercials intervals from the obtained segments. Then the presence of logo in music interval is checked. If a logo is found, it is marked as a boundary and further execution is skipped for the total running time of the show. After this, the program looks for a new boundary and repeats this until the end of the recording. 

To segment a video file, the following two ways can be used:

**1. From commandline**
```
git clone https://github.com/awani216/BoundaryDetection.git
cd BoundaryDetection/codes
./linux_installation.sh
python3 showSegmentation.py showSegment -i <inputVideoFile> -st <subtitleFile>
```

> This will create the output boundary file at "files_generated/visualAnalysis/boundary.txt" and video will be segmented in the folder "files_generated/visualAnalysis"

**2. Customising showSegmentation.py file.**\
    Simply look at the help and change the values of required fields. Then run
```
python3 showSegmentation.py showSegment
``` 

### Methods Employed
1. [Audio Analysis](https://github.com/awani216/BoundaryDetection/wiki/Audio-Analysis)
2. [Visual Analysis](https://github.com/awani216/BoundaryDetection/wiki/Visual-Analysis)
3. [Textual Analysis](https://github.com/awani216/BoundaryDetection/wiki/Textual-Analysis)
4. [Boundary Frames Extraction](https://github.com/awani216/BoundaryDetection/wiki/Boundary-Frames-Extraction)

### Future Scope
**1. Audio Analysis**\
The module for the proper speech and music detection is finished. One can use them to collect the dataset of theme music. Then one can identify the show boundary by retrieving the theme music with the help of vitrivr.

**2. Text Analysis**\
The model for the bag of words is complete. It only requires a proper dataset of words that can accompany a boundary.

### Todo
**1. Commercial Classification correction**\
Initially, the module is dependent on captions file for identifying the commercial segments. However, after initial analysis, it is identified that commercials are not marked correctly. A better way for commercial detection is required.

**2. Frames dataset collection for different V-type**\
A dataset of the V2 type video is available. The sample can be found here: [Sample Templates for V2 type videos](https://github.com/awani216/BoundaryDetection/tree/master/files_used/visualAnalysis/template).\
Similar kind of dataset is required for other types of video as well.