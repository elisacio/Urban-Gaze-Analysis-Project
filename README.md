
# Urban Gaze Analysis Project

The aim of this project is to use the data collected by eye tracking glasses in order to analyze a cyclist's attention in an urban setting. To do so, we process the video frame by frame: we project the cyclist's gaze in the current frame and in the meantime we segment the frame (We use the Mask2Former segmentation algorithm already pre-trained on the Cityscapes dataset). Then, we retrieve the class associated to the region to which the gaze belongs, and we store this information. Once all the video is processed, we display a timeline of all the objects that got the cyclist's attention.

## Project Structure

```
urban-gaze-analysis/
├── run.py                  # main code
├── requirements.txt        # requirements
├── data/                   # data
├── gaze_scene_analysis/    # source code
│   ├── loaders/            # Eye tracking data and video loaders
│   ├── preprocessing/      # Preprocessing code
│   └── segmentation/       # Segmentation code
└── tests/                  # Evaluation code
```

NB: the data files could not be uploaded on git because their size.


## Usage guide

To run the code, use this command:

```sh
python run.py
```
