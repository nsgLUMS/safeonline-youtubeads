# safeonline-youtubeads

This document provides a detailed overview of the project structure, datasets, and the code used for analysis and data collection.

## Note on sharing and reuse

© 2025–2027 LUMS 

This work was supported by the Safe Online grant.

**Permission required for reuse.** All rights reserved by the authors (see DATA_USE_AGREEMENT.md).
If you wish to access, cite, or reuse any part of the dataset or manuscript, please read DATA_ACCESS_REQUEST.md and contact the corresponding author at: <zafar.qazi@lums.edu.pk>, <ihsan.qazi@lums.edu.pk>, <abdullahghani2002@gmail.com>.


## 1. Project Overview

## 1. Project Overview

This repository contains a large-scale collection and labeling of advertisements appearing on child-oriented YouTube videos. The dataset spans 22,766 ad impressions collected across 30 countries from channels designated as "Made for Kids." Ads were surfaced by simulating viewers and were manually annotated by two independent annotators for age appropriateness and relevance, producing a labeled corpus of 5,611 video ads. Labels are organized into a primary classification (`inappropriate`, `child-directed`, `irrelevant`, or `ambiguous`) and a secondary tag providing more granular detail. The dataset is designed to support reproducible research into the safety of advertising ecosystems targeting children, with particular attention to cross-regional variation in ad content and the feasibility of automated appropriateness detection.

## 2. Directory Structure

The project is organized into two main folders: `Code` and `Data`.

```
.       
└── Data/
    ├── videos_dataset_subset.csv
    ├── labeled_sample_set.csv
    └── main_videos.csv
```

## 3. Data

The `Data` folder contains all the datasets used in this project.

### **3.1 `videos_dataset_subset.csv`**

This is a sample of 1,000 ads from the main dataset containing 22,766 cleaned ad impressions.

*   **Relevant Columns:**
    *   `Main Video Details`: Information about the main video hosting the ad.
    *   `Main Video ID`: Unique identifier for the main video.
    *   `Country`: The country where the ad impression was recorded.
    *   `Ad ID`: Unique identifier for the ad.

### **3.2 `labeled_sample_subset.csv`**

This dataset consists a sample of 500 from the 5,611 ad samples manually annotated by two annotators to reach a consensus.

*   **Relevant Columns:**
    *   `Main Video Details`, `Main Video ID`, `Country`, `Ad ID`: Same as above.
    *   `primary_tag`: The main classification of the ad, which can be `inappropriate`, `child-directed`, `irrelevant`, or `ambiguous`.
    *   `secondary_tag`: Provides a more detailed explanation for the assigned `primary_tag`.

### **3.3 `main_videos.csv`**

This dataset contains information about the top 25 videos from the top 100 "Made for Kids" channels, as ranked by Social Blade.

*   **Relevant Columns:**
    *   `channel_id`: Unique identifier for the channel.
    *   `video_id`: Unique identifier for the video.
    *   `video_title`: The title of the video.
    *   `length`: The duration of the video.
    *   `upload_date`: The date the video was uploaded.
    *   `views`: Total number of views.
    *   `is_short`: A flag to indicate if the video is a YouTube Short.
    *   `rank`: The ranking of the video.


## Citation

If you use this dataset, please cite:

```bibtex
@misc{safeonline_youtubeads_2025,
  author       = {Qazi, Zafar and Qazi, Ihsan and Ghani, Abdullah},
  title        = {safeonline-youtubeads},
  year         = {2025},
  publisher    = {GitHub},
  howpublished = {\url{https://github.com/nsgLUMS/safeonline-youtubeads},
}
```