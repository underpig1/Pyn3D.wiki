# Project Starting Guide
## Creating an Ocean and Boat
### Start with the basics:
```Python
from Pyn3D import *

init()
# initialize window
cam = Camera(pos = (0, 0, -5))
mouse = Mouse()
# creates a camera and mouse object

Light(pos = (0, 3, 0), strength = 10)
# creates a light object

while True:
    window(cam)
    # updates the window
```
Begin your project with the initialization:
```Python
from Pyn3D import *

init()
# initialize window
```
Add a camera and mouse:
```Python
cam = Camera(pos = (0, 0, -5))
mouse = Mouse()
# creates a camera and mouse object
```
Add a light object:
```Python
Light(pos = (0, 3, 0), strength = 10)
# creates a light object
```
And add the update script:
```Python
while True:
    window(cam)
    # updates the window
```
### Next, we will add a plane for our ocean and an ocean material:
```Python
oceanMaterial = Material(color = (100, 100, 150), emission = 5)
ocean = Plane(pos = (0, 0, 0), size = 100, material = oceanMaterial)
```
Then we can subdivide it randomly:
```Python
import random

for i in range(100):
     try:
         ocean.subdivide(random.randint(0, len(ocean.faces)))
     except:
          pass
```
And add a softbody to the ocean physics:
```Python
ocean.physic = ["softbody"]
```
And now we need to add the `physics()` function to the while True loop:
```Python
while True:
    window(cam)
    # updates the window
    ocean.physics()
```
### Ocean:
```Python
from Pyn3D import *
import random

init()
# initialize window
cam = Camera(pos = (0, 0, -5))
mouse = Mouse()
# creates a camera and mouse object

Light(pos = (0, 3, 0), strength = 10)
# creates a light object

oceanMaterial = Material(color = (100, 100, 150), emission = 5)
ocean = Plane(pos = (0, 0, 0), size = 100, material = oceanMaterial)

for i in range(100):
     try:
          ocean.subdivide(random.randint(0, len(ocean.faces)))
     except:
          pass

ocean.physic = ["softbody"]

while True:
    window(cam)
    # updates the window
    ocean.physics()
```
### Next we will create some polygons for our boat:
```Python
boatMaterial = Material(color = (50, 10, 10))
boatLeft = Polygon(pos = (0, 5, 0), material = boatMaterial, args = [(-10, 0, 0), (0, 0, -3), (10, 0, 0), (5, -5, 0), (-5, -5, 0), (5, -5, 0), (-10, 0, 0)])
boatRight = Polygon(pos = (0, 5, 0), material = boatMaterial, parent = boatLeft, args = [(-10, 0, 0), (0, 0, 3), (10, 0, 0), (5, -5, 0), (-5, -5, 0), (5, -5, 0), (-10, 0, 0)])
```
And add a collider, softbody, and gravity
```Python
boatLeft.physic = ["softbody", "gravity", "collider"]
boatRight.physic = ["softbody", "gravity", "collider"]
ocean.physic = ["softbody", "collider"]
```
```Python
while True:
    window(cam)
    # updates the window
    ocean.physics()
    boatLeft.physics()
    boatRight.physics()
```
And finally add a Physics World, make the boat move, and parent the camera:
```Python
PhysicsWorld(gravity = 0.01, force = (0.01, 0, 0)
cam.parent = boatLeft
boatLeft.physic = ["softbody", "gravity", "collider", "force"]
boatRight.physic = ["softbody", "gravity", "collider", "force"]
```
```Python
while True:
    window(cam)
    # updates the window
    ocean.physics()
    boatLeft.physics()
    boatRight.physics()
```
### Finished Ocean with Boat:
```Python
from Pyn3D import *
import random

init()
# initialize window
cam = Camera(pos = (0, 0, -5))
mouse = Mouse()
# creates a camera and mouse object

PhysicsWorld(gravity = 0.01, force = (0.01, 0, 0))
Light(pos = (0, 3, 0), strength = 10)
# creates a light object

boatMaterial = Material(color = (50, 10, 10))
boatLeft = Polygon(pos = (0, 5, 0), material = boatMaterial, args = [(-10, 0, 0), (0, 0, -3), (10, 0, 0), (5, -5, 0), (-5, -5, 0), (5, -5, 0), (-10, 0, 0)])
boatRight = Polygon(pos = (0, 5, 0), material = boatMaterial, parent = boatLeft, args = [(-10, 0, 0), (0, 0, 3), (10, 0, 0), (5, -5, 0), (-5, -5, 0), (5, -5, 0), (-10, 0, 0)])

cam.parent = boatLeft
boatLeft.physic = ["softbody", "gravity", "collider", "force"]
boatRight.physic = ["softbody", "gravity", "collider", "force"]

oceanMaterial = Material(color = (100, 100, 150), emission = 5)
ocean = Plane(pos = (0, 0, 0), size = 100, material = oceanMaterial)
ocean.physic = ["softbody", "collider"]

for i in range(100):
     try:
          ocean.subdivide(random.randint(0, len(ocean.faces)))
     except:
          pass

ocean.physic = ["softbody"]

while True:
    window(cam)
    # updates the window
    ocean.physics()
```