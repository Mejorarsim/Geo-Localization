# Geo-Localization Analysis of Tweets

This project analyses the spatial distribution of tweets in London using a geo-tagged dataset. It organises tweets into a grid, builds a newsworthiness score from reference sets of high and low quality tweets, and applies that score to the geo-tagged data.

## Overview

The notebook does three things:

1. **Organises tweets into 1 km x 1 km grid cells across London.**
2. **Builds a newsworthiness scoring method** from high quality, low quality and background tweets.
3. **Scores the geo-tagged tweets** and examines how newsworthy tweets are spread across the city.

## Files

| File | Purpose |
| --- | --- |
| `Web_Science.ipynb` | The full analysis |
| `Geo Localization Analysis.mp4` | A short walkthrough of the project |

## Dataset

The dataset is not included in this repository. The notebook expects these JSON files in its data folder:

- **Geo-tagged tweets:** `geoLondonSep2022_*.json`
- **Background tweets:** `bgQuality.json`
- **High quality tweets:** `highQuality.json`
- **Low quality tweets:** `lowQuality.json`

## Installation

```bash
pip install nltk geopandas matplotlib numpy pandas seaborn shapely jupyter
```

## Usage

1. Place the JSON files in a folder and set the data path at the top of the notebook to that folder.
2. Open `Web_Science.ipynb` in Jupyter and run the cells in order.

The notebook will:

- Combine and preprocess the tweet data
- Calculate tweet density in 1 km x 1 km grid cells
- Apply newsworthiness scoring to the tweets
- Plot the results

## Methods

### 1. Grid based spatial analysis

- **Haversine distance:** calculates the distance between two locations.
- **Grid dimensions:** works out the number of rows and columns needed to cover London.
- **Tweet distribution:** counts the tweets in each grid cell.

### 2. Newsworthiness scoring

- **Preprocessing:** tokenises tweets and removes stopwords.
- **Term frequencies:** computes term and document frequencies.
- **Likelihood ratios:** compares how often each term appears in high quality, low quality and background tweets.
- **Scoring:** assigns each tweet a newsworthiness score from the likelihood ratios of its terms.

### 3. Analysis and visualisation

- **Distributions:** histograms and heatmaps of tweet counts and newsworthiness scores.
- **Statistics:** summary statistics of tweet distribution across grid cells.

## Discussion

- **Spatial distribution:** tweet density varies significantly across London, with some areas far more concentrated than others.
- **Newsworthiness:** the score helps filter tweets and identify those more relevant for analysis. The chosen threshold separates high and low newsworthy tweets with a reasonable balance between sensitivity and specificity.

## Author

Simran Garg, [github.com/Mejorarsim](https://github.com/Mejorarsim)
