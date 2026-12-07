# Deep Learning Data Preprocessing, Lab 04

ITAI2377, Module 04 Preprocessing Data for Deep Learning. My journal is
L04_Journal_Xueqin_Zhou_ITAI2377.pdf.

## Problem Statement

Deep learning models cannot use raw data as it is. Images, text, time series, video, and
audio all need to be cleaned and shaped first. This lab prepares five kinds of data so a
model can use them.

## Approach and Methodology

I worked through five data types, one by one:

1. Image: I used OpenCV and scikit-image to load and prepare images.
2. Text: I used NLTK to split text into tokens, remove stopwords, and lemmatize words.
3. Time series: I used pandas to handle dates and fill in missing values.
4. Video: I used OpenCV to read video frames.
5. Audio: I used librosa to load and prepare audio.

Each part follows the same pattern: load the data, look at it, clean it, and check the result
before moving on.

## Results and Evaluation

The notebook L04_Notebook_Xueqin_ITAI2377.ipynb has 14 cells, with 7 code cells. It runs
with zero errors. I checked each step by looking at the output before I moved to the next
one, so a mistake in one part could not hide in a later part.

## Learning Outcomes

I learned that preprocessing is different for each kind of data, and that the same idea
applies to all of them: look at the data first, clean what is wrong, and check the result.
I also learned the basic tools for each type: OpenCV for images and video, NLTK for text,
pandas for time series, and librosa for audio.

## Requirements and Dependencies

- Python 3
- Jupyter Notebook or Google Colab
- OpenCV (cv2)
- scikit-image
- NLTK
- pandas
- librosa

To run it, open L04_Notebook_Xueqin_ITAI2377.ipynb in Colab or Jupyter and run the cells
from top to bottom.

## Sample Data

The notebook uses the small sample data that comes with the lab, and it loads the data
from the libraries used in each part. No extra download is needed. The journal PDF in this
folder explains each step in my own words.
