# Visualizing Filters and Feature Maps in VGG16

When I first started learning Convolutional Neural Networks (CNNs), one question kept coming to my mind:

**"What exactly is happening inside a CNN when it classifies an image?"**

Most tutorials explain how to build and train a CNN, but very few explain what the network actually learns and how it gradually understands an image.

This notebook is my attempt to answer those questions.

The implementation is inspired by a tutorial from [Machine Learning Mastery](https://https://machinelearningmastery.com/how-to-visualize-filters-and-feature-maps-in-convolutional-neural-networks/), but instead of simply running the code, I wanted to understand every single step. While going through it, I found several concepts confusing—especially filter dimensions, feature maps, and why different layers produce completely different outputs. This notebook documents everything I learned along the way in the simplest language I could.

## What I have learnt and somone one reading it will learn.
- How a pre-trained VGG16 model is structured.
- What convolutional filters actually are.
- Why filter weights have four dimensions.
- How to calculate the parameters of a convolutional layer.
- How feature maps are generated from an input image.
- Why some filters activate while others remain inactive.
- How the representations change as we move from shallow - layers to deeper layers of the network.
- Why CNNs gradually learn from simple edges to meaningful object representations.

## Goal

The goal of this notebook is not to train a CNN, but to remove the mystery behind one.

By visualizing filters and feature maps at different stages of the VGG16 architecture, we can see how the network transforms a simple image into meaningful features that eventually help it recognize objects.

If you're someone who has ever looked at a CNN and thought,

"I know the code works, but I don't really know what's happening inside,"

then this notebook is for you.

## This notebook is part of my Deep Learning learning journey. My aim isn't just to build models, but to understand the intuition behind every concept and document that journey in a way that's easy for anyone to follow.