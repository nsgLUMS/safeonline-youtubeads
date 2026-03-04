# safeonline-youtubeads

This document provides a detailed overview of the project structure, datasets, and the code used for analysis and data collection.

## Note on sharing and reuse

**Permission required for reuse.** All rights reserved by the authors (see DATA_USE_AGREEMENT.md).
If you wish to access, cite, or reuse any part of the dataset or manuscript, please read DATA_ACCESS_REQUEST.md and contact the corresponding author at: <zafar.qazi@lums.edu.pk>.


## 1. Project Overview

We present the first systematic advertiser-level audit of children’s
video advertising, analyzing 22,760 ad impressions from 2,928 ad-
vertisers across 30 countries. Advertiser characteristics, verifica-
tion status, geographic origin, and cross-border targeting emerge
as critical yet overlooked predictors of ad safety: in regions with
weaker online child-protection policy, unverified advertisers are
3–4× more likely to serve age-inappropriate ads, and specific source
countries (notably Ecuador and Lebanon) disproportionately supply
age-inappropriate ads to vulnerable Arab and South Asian audi-
ences, pointing to advertiser-focused interventions as essential. We
also provide cross-regional evidence linking policy to safety out-
comes: children in regions with weaker regulation face ∼3.6× more
inappropriate exposure, reflecting weaker verification enforcement,
language-specific risks, and regulatory gaps. Finally, a metadata-
only baseline (Random Forest) attains 84.9% accuracy and 76.9%
F1 for automated appropriateness detection, indicating feasibility
for scalable, advertiser-aware moderation. To support reproducible
research, we release a corpus of 5,611 video ads with qualitative
labels for age appropriateness and relevance.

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
    *   `Video Ads`: Details about the video ad.
    *   `Ad ID`: Unique identifier for the ad.
    *   `Advertiser Name`: The name of the advertiser.
    *   `Advertiser Location`: The geographical location of the advertiser.
    *   `Verified`: A boolean indicating if the advertiser is verified.
    *   `ad_id_clean`: A cleaned version of the ad ID.
    *   `main_id_clean`: A cleaned version of the main video ID.
    
    > **Note:** The advertiser attributes (`Advertiser Name`, `Advertiser Location`, `Verified`) are central to our analysis.

### **3.2 `labeled_sample_subset.csv`**

This dataset consists a sample of 500 from the 5,611 ad samples manually annotated by two annotators to reach a consensus.

*   **Relevant Columns:**
    *   `Main Video Details`, `Main Video ID`, `Country`, `Video Ads`, `Ad ID`: Same as above.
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