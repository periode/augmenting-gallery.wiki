# Raycasting resources

---

This tutorial walks you through some basic raycasting techniques. You can find the **[full Unity Project here](https://github.com/periode/augmenting-gallery/blob/master/code/RaycastingBasics.zip)**.

---

## What is raycasting?

Raycasting is the name of the technique that allows the computer to project a point on a 2D plane (i.e your screen) into a 3D world (i.e. the Unity scene), by drawing a virtual ray from a single point and towards a given direction. Essentially, **raycasting allows us to figure out which object we are clicking on**. You can find a more thorough explanation by watching this [Unity video](https://www.youtube.com/watch?v=EINgIoTG8D4).

## How do we raycast?

In order to calculate a raycast, you need *at least* 3 things:
- A **ray** which will go through our scene. To construct such a ray we need:
- - A **point** to start from.
- - A **direction** in which to go.
- A **variable** to store information about any object that was hit.


The **point** that we will start from is going to be where our user has clicked (or tapped). In Unity, we achieve this by declaring:
```
Vector3 startPoint = Input.mousePosition;
```

The **direction** that we want to go towards is the *forward direction of the camera*, which is another way of saying we are pointing ahead of us. To do that, we use the function `Camera.main.ScreenPointToRay`, which turns a point into a ray, in the forward direction of the camera.
```
Ray theRay = Camera.main.ScreenPointToRay(startPoint);
```

Our ray is then going to go in a straight line, until it hits something. We can store the information about that hit in a **variable** of type `RaycastHit`. This will allows us to access information about the object that was just hit.

```
RaycastHit hitInfo;
```

## The Unity Physics.Raycast() function

Unity has a lot of different versions of the `Physics.Raycast` function, depending whether or not you want to specify a maximum distance, some objects to ignore, create the ray beforehand, etc. You can find all of them on their [documentation page](https://docs.unity3d.com/ScriptReference/Physics.Raycast.html). For now, the one we will use looks like this:
```
Physics.Raycast(theRay, out hitInfo);
```

This is a function that returns `true` if it has hit something. So we can wrap it inside an `if-statement` like this:

```
if(Physics.Raycast(theRay, out hitInfo){
//--------
//-- the code here only gets executed if the raycast has hit something
//--------

    Debug.Log("I've hit something!");
}
```

**IMPORTANT**: raycasting is a `Physics` function, which means it only takes into account objects that are physics-based, i.e. GameObjects that have a Collider on them. If you want a GameObject to react to a raycast, you must **make sure it has a Collider component** to it.

When running the code below, we will see `I've hit something!` appear in our Unity Console whenever we hover with the mouse above an object.

```
void Update(){
    Vector3 startPoint = Input.mousePosition;

    Ray theRay = Camera.main.ScreenPointToRay(startPoint);
    RaycastHit hitInfo;

    if(Physics.Raycast(theRay, out hitInfo, 100)){
      Debug.Log("We've hit something!");       
    }
}
```

But this function here only tells us **if** we've hit something, and not **what** we've hit. So now we are going to access the `hitInfo` to learn more about what we've just hit. For instance, we might want to know the name of the GameObject we've just hit.

To do that, we can access the `transform` that is connected to the [RaycastHit](https://docs.unity3d.com/ScriptReference/RaycastHit.html) type. From the `transform`, we can access the `gameObject`. From the `gameObject`, we can access the `name`. To make it shorter, we can store the `GameObject` in a variable like so:

```
GameObject objectHit = hitInfo.transform.gameObject;
```

The result would look like this:

```
void Update(){
    Vector3 startPoint = Input.mousePosition;

    Ray theRay = Camera.main.ScreenPointToRay(startPoint);
    RaycastHit hitInfo;

    if(Physics.Raycast(theRay, out hitInfo, 100)){
      GameObject objectHit = hitInfo.transform.gameObject;
      Debug.Log("The name of the object we've just hit is " + objectHit.name);       
    }
}
```

Finally, you've noticed that this would draw a ray *every single frame*. We might just want that to happen when our user clicks on the mouse. To do so, we wrap the code we already have inside another `if-statement` which checks if a mouse button has been pressed:

```
void Update(){
    if(Input.GetMouseButtonDown(0)){
      Vector3 startPoint = Input.mousePosition;

      Ray theRay = Camera.main.ScreenPointToRay(startPoint);
      RaycastHit hitInfo;

      if(Physics.Raycast(theRay, out hitInfo, 100)){
        GameObject objectHit = hitInfo.transform.gameObject;
        Debug.Log("The name of the object we've just hit is " + objectHit.name);       
      }
    }
}
```

Great! Now every time the user clicks on an object with a collider attached to it, we will see the name of the object display in the Console.

## Why would I even want to raycast?

Now that we tell which object we are hitting with our `Ray`, we can use that to our advantage by triggering functions whenever we hit an object. It's very similar to how a `Button` works: when you click on the button, a public function gets called. So let's modify our existing code so that: *when a user clicks on an object named Target, this object's size doubles*.

This will happen in two parts:
- First, we need to attach a script on our `Target` object, and inside this script will be a public function `MakeSizeDouble()` which will make our object grow. We will call that script **TargetManager.cs**.
- Second, we will need to be able to call this script from our raycasting script, which we will call **RaycastManager.cs**

Here is the function that we should have on the target object, a simple *public* function which multiplies the scale of the object by 2:

**TargetManager.cs**

```
public void MakeSizeDouble(){
  transform.localScale = transform.localScale*2f;
}
```

Now, the way we access this public function from another script is by getting its attached script just like any other Component:
```
GameObject targetObject = GameObject.Find("Target");
targetObject.GetComponent<TargetManager>().MakeSizeDouble();
```

So now, we can adapt the snippet above to call `MakeSizeDouble()` from our other script:

**RaycastManager.cs**


```
void Update(){
    if(Input.GetMouseButtonDown(0)){
      Vector3 startPoint = Input.mousePosition;

      Ray theRay = Camera.main.ScreenPointToRay(startPoint);
      RaycastHit hitInfo;

      if(Physics.Raycast(theRay, out hitInfo, 100)){
        GameObject objectHit = hitInfo.transform.gameObject;
        Debug.Log("The name of the object we've just hit is " + objectHit.name);
        
        if(objectHit.name == "Target"){
          objectHit.GetComponent<TargetManager>().MakeSizeDouble();
        }
      }
    }
}
```
