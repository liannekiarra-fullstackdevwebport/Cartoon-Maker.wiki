Welcome to the Cartoon-Maker wiki!


Making plan for Cartoon Maker 

Cartoon Maker is a simple example of a animation project.

Tools to use 

VSCode IDE
Blender 
Python libraries 


This application is to turn image portraits entered by users and turn them into a cartoon style image.
The cartoon style is implemented using Blender and is coded in Python.

Detect the specific vertices of the real image. These vertices are then plotted into an axis. The vertices are to be translated and adjusted in blender. 

Steps for the creation of the cartoon image

- retrieving the vertices from the real image 
- colour detection for each vertex (colour values can be estimated during vertex assembly)
- the vertices from the original image is stored as a dataset
- vertices from the real image is used to declare the vertices in a different axis that is used by blender
- blender scripting to draw on the axis.
