#**Project #1: Finding Lane Lines on the Road** 
[![Udacity - Self-Driving Car NanoDegree](https://s3.amazonaws.com/udacity-sdc/github/shield-carnd.svg)](http://www.udacity.com/drive)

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


![Image]((https://cloud.githubusercontent.com/assets/1965750/23597928/6b1322be-01fc-11e7-975a-6c7e76667063.jpg)

### 2. Gaussian blur
Gaussian blur is a filter which smooths our image. It's an important part of the pre-processing stage because it helps reduce the image noise.

It's important to know that an odd-sized filter is needed for the Gaussian blur to work.

      gaussianImage = gaussian_blur(grayImage, 5)
    
### 3. Canny edge conversion
Canny edge conversion is the first step on starting to look for the lines. Given a low and high threshold, the algorithm first detects strong edge (strong gradient) above the high threshold and include those. Then pixels between the low and high threshold will be included only if they are part of a line of strong edges (higher than high threshold).

The algorithm returns a binary image with the edges on white and everything else on black.

     cannyImage = canny(gaussianImage, 200, 257)

### 4. Mask area of interest

     ysize = image.shape[0]
     xsize = image.shape[1]
     vertices = np.array([[(140,ysize),(xsize-50, ysize), (xsize/2+20, ysize/2+40), (xsize/2-20, ysize/2+40)]], dtype=np.int32)
     maskedImage = region_of_interest(cannyImage, vertices)

### 5. Hough transform
### 6. Lines post-processing




