Welcome to the SOILIE Wiki!

# What is SOILIE? - still messy, needs edit
The Science of Imagination Laboratory Imagination Engine (SOILIE) is a program designed to cognitively model 2D visual images that functionally resemble human imaginings given the same input. The goal of the _Science of Imagination Labratory_ is to understand how people generate visual scenes in their heads and to understand it well enough to replicate it with computer software. The SOILIE model is composed of multiple subsystems and databases that together take an initial query and generate a rendered image of a 2D scene depicting the initial query and several semantically related objects along with it.  For example, the query "dog" would retrieve an image of a dog, but also several associated co-occurring images of objects such as "leash", "man", and "tree". 

Used as a proxy for human perceptual memory, SOILIE's dataset is a collection of over fifty thousand images and more than ten thousand object labels derived from a combination of two online games created by Luis von Ahn: the "ESP Game" (1) and "Peekaboom". In the ESP Game, two randomly assigned players who have no direct communication between one another attempt to describe an image of a scene using the same words. When both partners describe the image using the same word, a point would be received and a new image shown. The game lasts a total of three minutes resulting in semantically related label correlations of objects in images often found together such as "car" and "road".

In Peekaboom, a similar strategy takes place between two randomly assigned players, but instead focuses on the position of objects within the image of a scene. Player one, "the boomer", is given an image as well as an associated label of an object found within the image. This is all hidden to player two, "the peeker", who sees a blank screen. Using clicks of their mouse, player one reveals portions of the image to player two who attempts to guess the label of the object being revealed by the first player. After a few clicks the object in the image often becomes recognizable, such as a "tree". When player two correctly guesses the label, points are awarded. Since the boomer player often reveals the object the label describes in the scene image first, the database of Peekaboom contains the locations of objects in the images. This tracking of object locations allows for spatial relations within SOILIE. The sky is often above the car, and the road below both. The end result of these two games taken together is a large dataset of semantically correlated labels to associated objects, as well as point clouds allowing for spatial relationships.  

Work continues to be done on SOILIE by The Science of Imagination Laboratory to implement several cognitive capacities thereby creating a more robust model of human visual imagination consistent with empirical findings in cognitive science. See (x) for an example of how the ambiguity of homonyms such as "mouse", computer versus mammal, was resolved in SOILIE. 

# SOILIE Installation Instructions

1. Install python 3.6 or later

2. Pip Install the following packages:
* NumPy
* PyGame
* Pillow
* NLTK
* urlib
* requests

3. Ensure that the _soile-master_ > _FileData_ folder contains the _peekaboom_ folder

4. Open the _peekabook_ folder and verify it contains the folders _images_ and _results_
 
5. Verify that the text document _image_names_ is in the _FileData_ folder.
   * If _image_names_ is missing, run _image_data_organize.py_ which can also be found in the _FileData_ folder, and wait for it to complete. 

6. Open FileData's **pyu.py** in IDLE 

7. Execute the script by pressing F5

### Once SOILIE runs, perform the following steps as prompted:
```
Use ImageNet or Peekaboom [I/P]?
P
```
```
Use Oracle or Coherencer
C
```
```
Please pick degree of coherence:
weak, moderate, or strict[W/M/S]?
M
```
```
Display or save image[D/S]?
D
```
```
Use background image?[Y/N]?
N
```
```
Use cut and fill[Y/N]?
N
```
```
Please insert single word query. `

```

## Relevant Publications
[testing a link](https://www.google.ca/)
[Labeling Images with a Computer Game](https://www.cs.cmu.edu/~biglou/ESP.pdf)
