# SIFT Feature Matching

This project implements SIFT (Scale-Invariant Feature Transform) feature detection and feature matching using OpenCV.

## Technologies
- Python
- OpenCV
- NumPy
- Matplotlib

## Features
- Detects image keypoints using SIFT
- Extracts feature descriptors
- Matches descriptors using Brute-Force Matcher
- Applies Lowe’s ratio test to filter good matches
- Visualizes matched feature points between images
- Saves matching results as output images

## Project Structure
```text
sift-feature-matching/
├── README.md
├── sift_matching.py
├── requirements.txt
├── images/
│   ├── image1.jpg
│   └── image2.jpg
└── results/
    └── sift_matches.jpg
