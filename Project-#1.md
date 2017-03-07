#**Project #1: Finding Lane Lines on the Road** 
[![Udacity - Self-Driving Car NanoDegree](https://s3.amazonaws.com/udacity-sdc/github/shield-carnd.svg)](http://www.udacity.com/drive)


<p align="center">
  <img src="https://github.com/ricardoet/self-driving-car-nanodegree/blob/master/Term%201%20-%20Computer%20Vision%20and%20Deep%20Learning/Project%201%20-%20Finding%20Lane%20Lines/Project/steps/yellow.gif"/>
</p>

## Overview

When we drive, we use our eyes to decide where to go. The lines on the road show us where the lanes are and act as our constant reference for where to steer the vehicle. Naturally, one of the first things we would like to do in developing a self-driving car is to automatically detect lane lines using an algorithm.

For this project we were given a Jupyter Notebook to work on. Here's a quick [description](https://www.packtpub.com/books/content/basics-jupyter-notebook-and-python) of how Jupyter Notebooks work.

## Goals

The goal for this first project on the Nanodegree is to create a pipelines which allow us to identify (via a red line) the lanes where the car is driving, first on images and then on video. For this, we are prompted to use the knowledge learned mainly via the quizzes but we are open to use any other knowledge to further enhance our pipeline:
* [Color Selection](https://github.com/ricardoet/self-driving-car-nanodegree/tree/master/Term%201%20-%20Computer%20Vision%20and%20Deep%20Learning/Project%201%20-%20Finding%20Lane%20Lines/Quizzes/Quiz1%20-%20Color%20Selection)
* [Color Region](https://github.com/ricardoet/self-driving-car-nanodegree/tree/master/Term%201%20-%20Computer%20Vision%20and%20Deep%20Learning/Project%201%20-%20Finding%20Lane%20Lines/Quizzes/Quiz2%20-%20Color%20Region)
* [Canny Edges](https://github.com/ricardoet/self-driving-car-nanodegree/tree/master/Term%201%20-%20Computer%20Vision%20and%20Deep%20Learning/Project%201%20-%20Finding%20Lane%20Lines/Quizzes/Quiz3%20-%20Canny%20Edges)
* [Hough Transform](https://github.com/ricardoet/self-driving-car-nanodegree/tree/master/Term%201%20-%20Computer%20Vision%20and%20Deep%20Learning/Project%201%20-%20Finding%20Lane%20Lines/Quizzes/Quiz4%20-%20Hough%20Transform)

## Pipeline

### 1. Converting image to grayscale
Converting an image to grayscale has several pros. Luminance is far more important at identifying features in images than chrominance. It also makes it way less complex as we work with only one plane instead of the full RGB planes. While I have no doubt we'll be working with full-color images on the future, for this first project we don't need that.

      image = mpimg.imread('test_images/' + imageName)
      grayImage = grayscale(image)

![](https://github.com/ricardoet/self-driving-car-nanodegree/blob/master/Term%201%20-%20Computer%20Vision%20and%20Deep%20Learning/Project%201%20-%20Finding%20Lane%20Lines/Project/steps/original%20to%20grayscale.jpg)

---
### 2. Gaussian blur
Gaussian blur is a filter which smooths our image. It's an important part of the pre-processing stage because it helps reduce the image noise.

It's important to know that an odd-sized filter is needed for the Gaussian blur to work.

      gaussianImage = gaussian_blur(grayImage, 5)

![](https://github.com/ricardoet/self-driving-car-nanodegree/blob/master/Term%201%20-%20Computer%20Vision%20and%20Deep%20Learning/Project%201%20-%20Finding%20Lane%20Lines/Project/steps/gray%20to%20gaussian.png)

---    
### 3. Canny edge conversion
Canny edge conversion is the first step on starting to look for the lines. Given a low and high threshold, the algorithm first detects strong edge (strong gradient) above the high threshold and include those. Then pixels between the low and high threshold will be included only if they are part of a line of strong edges (higher than high threshold).

The algorithm returns a binary image with the edges on white and everything else on black.

     cannyImage = canny(gaussianImage, 200, 257)

![](https://github.com/ricardoet/self-driving-car-nanodegree/blob/master/Term%201%20-%20Computer%20Vision%20and%20Deep%20Learning/Project%201%20-%20Finding%20Lane%20Lines/Project/steps/gaussian%20to%20canny.png)

---
### 4. Mask area of interest
Afterwards, I masked the image to include only the lane we are interested in, knowing that our camera is static and always on the same position, this method works well.

Masking was done by trial and error calculating the best polygon that included the lanes I wanted to process.

     ysize = image.shape[0]
     xsize = image.shape[1]
     vertices = np.array([[(140,ysize),(xsize-50, ysize), (xsize/2+20, ysize/2+40), (xsize/2-20, ysize/2+40)]], dtype=np.int32)
     maskedImage = region_of_interest(cannyImage, vertices)

On the actual pipeline I obviously processed the output from canny edges to the masked function, but to illustrate this better the image below is the starting image masked.
![](https://github.com/ricardoet/self-driving-car-nanodegree/blob/master/Term%201%20-%20Computer%20Vision%20and%20Deep%20Learning/Project%201%20-%20Finding%20Lane%20Lines/Project/steps/original%20to%20masked.png)

---
### 5. Hough transform

---
### 6. Lines post-processing

## Potential Shortcomings
There's a ton of potential shortcomings on my algorithm, no wonder in real life we use DNN and not straightforward programming for this. Here are the top 3 potential shortcomings I found:

### 1. Change in road color
One of the obvious potential shortcomings (as we can see if we try to process the challenge video) is change of color in the road as our fine-tuning won't work because either it's too general and it fails to successfully identify only the lanes or it's too specific and fails to get the lanes on different conditions.

### 2. Difference in lighting day/night
Difference in lighting is another possible shortcoming. For this project we worked with 2 videos recorded in broad daylight. Identifying lanes at night would be much harder because of the smaller contrast (gradient). Canny edge conversion would have to be really fine-tuned and working with the car headlights would definitely be much harder.

### 3. Sharper edges misinterpretation
Getting close to a sharp curve/edge would definitely cause problems on the current algorithm. As we get closer and closer to, for example, a 90° turn, the lenght of the lane detected would get smaller and smaller until the cars gets right before the curve. At this point the algorithm will just stop working and identify lines at the end of the road or something else.

## Possible Improvements
As on the shortcomings, there's naturally a bunch of possible improvements I could make to make this algorithm better at recognizing lane lines. Here's my top 3:

### 1.

### 2.

### 3.



