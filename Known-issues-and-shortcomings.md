## Collision detection

* The implemented collision model for the table holes causes considerable computation overhead, as mentioned in [[ the collision wiki page | Collision & Physics]].

* In order to create space for the more complex hole collision bodies, the main floor collision body consists out of 3 box shapes. An example is shown in the following image, the red lines represent the outlines of the collision bodies. In cases where the ball speed is very slow, one might experience some unwanted behavior when a ball is crossing the borders of two collision body boxes.

![collision floor](https://dl.dropboxusercontent.com/u/16030070/cg-images/floor_collision.jpg)

In general gameplay, this is not very noticeable.