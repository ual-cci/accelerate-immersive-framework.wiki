There are numerous addons for A-Frame, generally from the A-Frame community, which allow you to add all sorts of features to A-Frame. In this walkthrough we'll look at adding physics to our A-Frame scene, and in doing so how to use these A-Frame addons.

---

### 1. Adding the Physics Engine

We are going to use an addon called [AFrame-Physics-System](https://github.com/n5ro/aframe-physics-system). Using addons in A-Frame is easy and follows along with the general A-Frame working method. Generally the addon exists as a seperate JavaScript file which you can either download and add locally on your machine, or you can often find a link for the addon hosted online somewhere. In our case we are going to add the physics engine using the following line inside our documents `<head></head>` tags:

```html
<script src="https://cdn.jsdelivr.net/gh/n5ro/aframe-physics-system@v4.0.1/dist/aframe-physics-system.min.js"></script>
```

Simple as that! This gives us access to all sorts of physics fun. When using links to addons online, as we are here, it's always worth going to the original source and making sure you have an up-to-date version - or at least the version which is compatible with the version of A-Frame you're using. Not normally something you'll need to worry about, but can sometimes cause an issue. We are trying to use the latest versions of everything in these guides.

Technically, as it stands, the physics engine doesn't really have an engine. We need to also include [Ammo.js](https://github.com/kripken/ammo.js/) which is the part which does all the optimised maths. This is also an easy one-line import:

```html
<script src="https://mixedreality.mozilla.org/ammo.js/builds/ammo.wasm.js"></script>
```

### 2. Adding Physics to Objects

Now is a good time to have a quick look at this example on Mimic to see what we're dealing with: [A-Frame Physics - Falling Box](https://mimicproject.com/code/6efc7226-ad09-ea3e-0ae2-f3c417fc9c72), code below:

[[https://github.com/ual-cci/accellerate-immersive-framework/blob/main/images/falling-box.png|alt=a falling box]]

```html
<!DOCTYPE html>
<html>
  <head>
    <script src="https://aframe.io/releases/1.2.0/aframe.min.js"></script>
    <script src="https://mixedreality.mozilla.org/ammo.js/builds/ammo.wasm.js"></script>
    <script src="https://cdn.jsdelivr.net/gh/n5ro/aframe-physics-system@v4.0.1/dist/aframe-physics-system.min.js"></script>
  </head>
  <body>
    <a-scene physics="driver: ammo;">
      <!-- YELLOW PLANE -->
      <a-plane ammo-body="type: static" 
               ammo-shape="type: box"
               position="0 -3 -10"
               rotation="-90 0 0"
               width="8"
               height="8"
               color="lightgrey"></a-plane>
      <!-- RED BOX -->
      <a-box ammo-body="type: dynamic" 
             ammo-shape="type: box"
             position="0 -1 -10" 
             width="3"
             height="1"
             depth="3"
             color="red"></a-box>
      <!-- BLUE BOX -->
      <a-box ammo-body="type: dynamic" 
             ammo-shape="type: box"
             position="0 0 -10" 
             width="2.5"
             height="1.5"
             depth="2.5"
             color="blue"></a-box>
      <!-- GREEN BOX -->
      <a-box ammo-body="type: dynamic" 
             ammo-shape="type: box"
             position="0 1.8 -10" 
             width="2"
             height="2"
             depth="2"
             color="green"></a-box>

      <!-- ORANGE BOX -->
      <a-box ammo-body="type: dynamic" 
             ammo-shape="type: box"
             position="0 3.8 -10" 
             width="1"
             height="2.5"
             depth="1"
             color="orange"></a-box>

      <!-- RED BOX -->
      <a-box ammo-body="type: dynamic" 
             ammo-shape="type: box"
             position="0 4.8 -10" 
             width="3"
             height="0.5"
             depth="3"
             color="red"></a-box>

      <!-- YELLOW BOXES -->
      <a-box ammo-body="type: dynamic" 
             ammo-shape="type: box"
             position="-1 5.2 -10" 
             width="0.5"
             height="0.8"
             depth="0.5"
             color="yellow"></a-box>
      <a-box ammo-body="type: dynamic" 
             ammo-shape="type: box"
             position="1 5.2 -10" 
             width="0.5"
             height="0.8"
             depth="0.5"
             color="yellow"></a-box>
      <a-box ammo-body="type: dynamic" 
             ammo-shape="type: box"
             position="0 5.2 -11" 
             width="0.5"
             height="0.8"
             depth="0.5"
             color="yellow"></a-box>
      <a-box ammo-body="type: dynamic" 
             ammo-shape="type: box"
             position="0 5.2 -9" 
             width="0.5"
             height="0.8"
             depth="0.5"
             color="yellow"></a-box>
    </a-scene>
  </body>
</html>
```

As you can see, there still isn't much code and it should still look quite familiar. We are starting a new `<a-scene>` and adding simple A-Frame `<a-box>`'s and a `<a-plane>` - pretty normal! But you'll see some things specific to the physics engine. First thing of note is how we actually add physics to our scene:

```html
<a-scene physics="driver: ammo">
```

You can see that we are explcitly telling the physics engine to use Ammo.js. Next let's look at the first object, the `<a-plane>`:

```html
<a-plane ammo-body="type: static" 
         ammo-shape="type: box"
         position="0 0 -4"
         rotation="-90 0 0"
         width="8"
         height="8"
         color="yellow"></a-plane>
```

> NB: The formatting in HTML is not very important, so here I've decided to put each attribute of this `<a-plane>` onto seperate lines to help readbility, but this isn't required. Often you will see each entity declared on a single long line, and that is also fine.

The `<a-plane>` here is the floor of our scene. The floor should not move and remain static compared to any other body in the scene, so we declare that with `ammo-body="type: static"`. Next we need to tell the engine what shape it is for it to be able to perform the maths involved with checking collisions. Although our plane technically has 0 depth (like a sheet of paper), that isn't very easy to compute with, so we tell Ammo that our `<a-plane>` is a box: `ammo-shape="type: box"`. Then we do some usual positioning; rotating; give it some dimensions and a colour.

Next lets look at a dynamic element, the blue box that falls into the scene:

```html
<!-- BLUE BOX -->
<a-box ammo-body="type: dynamic" 
       ammo-shape="type: box"
       position="2 10 0" 
       width="1" 
       height="1" 
       depth="1"
       color="blue"></a-box>
```

We want this entity to move in the scene and to react to other elements it might collide with, so we declare that with `ammo-body="type: dynamic"`. Everything else should seem pretty self-explanatory by now. Notice that we are setting the position of the box quite high up, so that when the scene runs it will fall down and hit the edge of the plane - just to demonstrate the physics in action.

That's all there is to it really! It's worth noting that natural physics like this is really computationally heavy, so if you make a large complex scene you might notice it slowing down - particularly if you are running it on a headset, through the headset browser (like the Oculus browser). But scenes need to get pretty big and have many dynamic objects before this is a problem.

---

# Task - Build a Tower

Building a tower is a natural thing to do when you have an infinite supply of building blocks, so let's do that! You now know how to place objects in a scene and add physics to them. [Use this basic scene as a starting point](https://mimicproject.com/code/017efbf6-60a1-fbf9-e70e-de74293f4d61):

[[https://github.com/ual-cci/accellerate-immersive-framework/blob/main/images/tower-base.png|alt=a starting point for a tower]]

Now just get creative! Here is my tower:

[[https://github.com/ual-cci/accellerate-immersive-framework/blob/main/images/simple-tower.png|alt=my tower]]