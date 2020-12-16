Building Tools provides a set of utilities to simplify adding materials to building objects. The tools are located in the second panel called
**Material Tools**. A brief description of the material tools panel has been given on the main usage page [here](https://github.com/ranjian0/building_tools/wiki/Usage#Materials).

We will explore the material tools using the example illustrated below.

![material-setup](https://user-images.githubusercontent.com/13909505/102330525-b179e000-3f9a-11eb-9154-4b51dda1ec97.png)

As seen from the image above, we have a building with common elements like a door, window, and roof. To the left in the material tools panel, we can see the corresponding face maps for the elements of the building e.g walls, roof, door, etc.

If we select the `walls` face map and click the `select` button just below, the result is as below.

![material-walls-select](https://user-images.githubusercontent.com/13909505/102331346-ca36c580-3f9b-11eb-87a1-d94ea539c09a.png)

**_Building Tools has kept track of which faces belong to a particular element. In this case, the walls face map has a record of all the wall faces for the building. This means users don't have to manually select faces when they want to add materials to particular elements._**

Continuing with our example, a user can quickly add a material to the wall faces by using the `Assign New Material` button while the `wall` face map is still selected. 

`Assign New Material` will create a new material and link all the faces in the wall face map to it. See for yourself:

![material-new](https://user-images.githubusercontent.com/13909505/102332604-5a293f00-3f9d-11eb-8a05-9587cedcabb7.gif)

If a user has their own materials, e.g linked from a library, clicking on the large material icon just below the `Assign New Material` button
will provide a list of existing materials that the user can assign to the current face map faces.

