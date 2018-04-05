Welcome to the LifePoints-412-Comp4 wiki!

## Easter Lab Report

### Objective:
The goal of this competition was to make a robot go around the room searching for "easter eggs" once the easter egg is found, a specific sound was to play and dock in front of said object. The docking means that they have to approach the object and be within the box drawn on the floor. The pictures below show the two different "easter eggs" as well as the box. 
![UA Logo](https://brainever.files.wordpress.com/2017/04/ua-1c-solid.jpg?w=322&h=421)
![AR TAG](https://brainever.files.wordpress.com/2017/04/ar_tag.jpg?w=286&h=421)
![Docking Schema](https://brainever.files.wordpress.com/2017/04/graph3.png?w=616)
### Background:
In the real world., a robot is required to locate itself within a map and then plan its way to a set destination.
We are trying to emulate both the mapping portion, as well as the cost planning portion and apply that upon our robot.
If this is successful, then we're able to move onto more complex examples such as SLAM.
SLAM otherwise known as Simultaneous localization and mapping, is a way for the robot to both map and localize itself. The real world also requires the robot to find navigate to specific goals and do specific things, therefore this competition is very valuable.  

### Material:
We're given a robot part of the TurtleBot 2 Family, specifically the TurtleBot2
As shown by the picture below. 
![Turtlebot family picture](http://www.turtlebot.com/assets/images/turtlebot_family.png)
We're also given a Asus Xtion Pro sensor which can both record RGB images and a depth image. It also has about a view of 58 degrees horizontal and a 45 degree vertical view.

However, we shrunk the base down until it's only one layer, for both the camera and the laptop to sit on top of. That unfortunately created some unforeseen problems. When the robot decelerated fast, the laptop would bump into the camera and reduce the field of view that the robot had. After this problem is repeated too many time, the robot would only be able to see the ground and nothing else, causing it to crash into walls and other things as it has "no vision". This problem was fixed by moving the camera to the bottom of our robot and thereby causing a very small and stable robot. 

### Hypothesis
Our hypothesis is that our robot will be able to traverse around a map following any given waypoints in the correct order and that through this it will be able to avoid any obstacles that are provided in front of the robot, without a loss in localization or missing any of the given waypoints. This will be achieved by using two ROS packages, one that uses AMCL for route planning and determining where the robot is located within a given map, and the other allows for waypoint selection to occur in a simple manner, allowing one to select any path for the robot to follow. As well,  our hypothesis includes the robot being able to find a easter egg using the side camera with feature matching and be able to stop in front of the easter egg while playing a sound.

### Approach:
Our approach was to use a side camera as well as a front camera. Therefore we would be able to detect the image using the side camera as well as still be able to navigate. 
![State machine here](https://cdn.discordapp.com/attachments/189921427716046848/431372538841661441/unknown.png)

#### Localization State:
Localization is just supposed to spread ACM particles and then clear the cost map. ACM particles are where the robot thinks it's at. And as the robot move, it eliminates where it possibly could be, and the particles will converge on a spot. 

#### Exploration State:
Exploration is supposed to follow way points given just like in competition 3. The idea was that we could give it about 4 different way points for the robot to follow and travel close to the wall and therefore be able to detect the Easter eggs. 

#### Found State:

#### Sound State:



### Final Results:
 
![Poor Robot Map from Brainever's team](https://brainever.files.wordpress.com/2017/04/untitled-drawing-1.png)

### Analysis:



### Conclusion
Lack of time sucks