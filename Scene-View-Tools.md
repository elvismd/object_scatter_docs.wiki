These tools are a main part of the workflow to manipulate the points in the scene

![image](https://user-images.githubusercontent.com/9807602/156809817-4f72045f-1700-4b3f-b0d9-baec98bdf276.png)

As you can see right after the Unity default tools we have 3 extra editor tools mode that only appear if you select an object that has an ``Object Scatter Path``.

## Selecting nodes
The first is the `Selection tool` which let’s you select any points in the scene.

![image](https://user-images.githubusercontent.com/9807602/156810112-7fbab9be-49f7-4b7b-9b55-836d324c1e22.png)

## Adding nodes
The second one is the ``Add tool`` that let’s you add a new point to the scene, keep in mind that it will add a point right after the last point of the path. 

![image](https://user-images.githubusercontent.com/9807602/156810261-fba62ca1-b15e-4dc4-87a5-64b14723f576.png)

### How it works
This adding tool tries to add a point at the intersection of **the two nearest points** at this location, **it doesn't** always works, so that's why there is two extra buttons on the ``Object Scatter Path`` inspector. If you have a node currently selected, you can add a node before/after.

![image](https://user-images.githubusercontent.com/9807602/156810614-e75c5961-c682-44f4-8a4d-3f172a091245.png)

## Removing nodes
Now to delete a point we simply select the `Remove tool` and choose a point from our curve.

![image](https://user-images.githubusercontent.com/9807602/156810715-abdc3eda-644e-481c-be2e-d68100c44a26.png)

![image](https://user-images.githubusercontent.com/9807602/156810951-cc11f540-eca5-41a1-9c82-58a4258b6ba5.png)

