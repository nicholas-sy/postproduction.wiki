**Python in Post-Production**

Nicholas Sy

Dr. Ray Toal

CMSI 499

Spring 2018

**Table of Contents**

*    [Bibliography](https://github.com/nicholas-sy/postproduction/wiki/Bibliography)
*    [Book Review](https://github.com/nicholas-sy/postproduction/wiki/Book-Review)
*    [Long Paper](https://github.com/nicholas-sy/postproduction/wiki/Nicholas-Sy-Porfolio---Python-in-Post-Production): Creating Proxy Video Files from RED Footage
*    [Short Paper](https://github.com/nicholas-sy/postproduction/wiki/Python-in-Post-Production-(Short-Paper)): Python in Post-Production
*    [Final Project](https://github.com/nicholas-sy/postproduction/blob/master/4K_Red_Raw_MP4_v4.py)
*    Selected Problems: [Euler #1](https://github.com/nicholas-sy/postproduction/blob/master/EulerProblem1_v2.py) [Euler #2](https://github.com/nicholas-sy/postproduction/blob/master/EulerProblem002.py) - Codingbat progress also shared via email.
*    [Tutorial Progress](https://github.com/nicholas-sy/postproduction/wiki/Tutorial-Progress) (blog)

**Summary**

In this course, Python in Post-Production,the first half of the semester was spent learning the Python programming language, primarily from the Python tutorial (https://www.python-course.eu/python3_class_and_instance_attributes.php) as well as the book, Dive into Python 3 (http://www.diveintopython3.net/index.html). Regular practice problems from Codingbat as well as more advanced problems from Project Euler ensured continued learning and development.

Readings primarily covered the general history of Python as well as its use in the post-production industry. In many cases, the uses of Python were specified in technical documents for software from visual effects and animation studios, such as Industrial Light & Magic (ILM) and Pixar Animation Studios. In other cases, some articles explained how Python is used in visual effects pipelines for efficient asset management and custom software extensions.

For the final project, I attempted to write a program that would transcode flat raw 4K footage from a RED camera to a compressed proxy video file with added contrast and color. With additional research on image manipulation within the Python library Pillow (a fork of Python Imaging Library, or PIL) as well as OpenCV, I managed to write a version of the program that would convert flat 4K TIF files of a raw RED clip to a 1080p AVI video with added contrast and saturation.