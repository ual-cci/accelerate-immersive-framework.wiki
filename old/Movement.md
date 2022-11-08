You may already have noticed but you can move around your scene using the arrow keys or the WASD keys on your keyboard (if you've ever played games on your computer this might come naturally to you). This is great as this comes automatically and you can start exploring your scene without adding any extra code.

There are ways to augment the movement controls however to further make it your own. A-Frame is designed to work across a number of platforms (desktop, mobile and near-enough all VR headsets available) so naturally this can become tricky to handle the inputs from a large array of devices. To to cover a lot of bases, we are again going to use an A-Frame plugin called [A-Frame Extras](https://github.com/n5ro/aframe-extras).

# 1. Basic Setup

As we have seen already, we just need the link to where is stored online (normally found on the project's page, normally on [GitHub](https://github.com/)) and then we can drop that in the `<head>` of our document, inside some `<script>` tags:

```html
<script src="https://cdn.jsdelivr.net/gh/donmccurdy/aframe-extras@v6.1.1/dist/aframe-extras.min.js"></script>
```

We are going to use an element of the A-Frame Extras library to handle various forms of control for us. To make use of it we need to be more explicit about where our player should be in the scene. The player in this case is actually a _camera_. We set up the camera like so:

```html
<a-entity movement-controls>
  <a-entity camera position="0 1.6 0" look-controls></a-entity>
</a-entity>
```

The outer `<a-entity>` is a wrapper object which we attach the `movement-controls` to. Anything placed inside this entity will move around with _us_ as we press the WASD keys, or the arrow keys. We have placed another `<a-entity>` inside which is the `camera` - this is effectively our _eye_ into the world. So no we can explicitly set where we want it to be - this is handy if you are creating a world and want the user to start in a specific place. We just give the camera a bit of height, and also give it `look-controls` - this means forward (the W or up key) will be in the direction we are looking, and we can look around by clicking and dragging with the mouse. This is what you get out-the-box with A-Frame, but by getting set up but with A-Frame Extras we can now have a bit more fun.

# 1. Flying

Flying around your seen is always fun, but also often a necessary way to debug if you have a large and complex scene. To add flying abilities to your player, simply enable it like so:

```html
<a-entity movement-controls="fly: true">
  <a-entity camera position="0 1.6 0" look-controls></a-entity>
</a-entity>
```

With that simple addition we are no longer bound to a ground plane. [Look up and around and move around with the WASD keys and have a go flying around! (Click here to give it a go)](https://mimicproject.com/code/0f190a9f-106e-fa85-5a09-4d711c6ee99d)

# 2. Player Objects

Sometimes there is good reason to _attach_ things to the player which move around with the user. A simple example of this is to add an object in front of the player. Take special note of the _nesting_ of entities below:

```html
<a-entity movement-controls="fly: true">
  <a-entity camera position="0 1.6 0" look-controls>
    <a-box position="0.5 0 -1" scale="0.5 0.5 0.5" color="#A2A"></a-box>
  </a-entity>
</a-entity>
```

We have placed the `<a-box>` _inside_ the `camera` entity (by inside I mean inside the `<a-entity camera ... > ... </a-entity>` tags). Much like the `camera` entity inherits the movements attached to its parent entity, anything we place _inside_ our camera entity will inherit the `look-controls` _and_ the movement. So this means the box we have placed in the scene will move around with us.

Just to make it a bit more interesting [take a look at this example where the box has been animated, flying around the player camera](https://mimicproject.com/code/a086bfbe-762a-db55-e41a-93d93fd389ad).

This gets much more exciting with physics! If we add physics to a geometry we have attached to the player, then the player can collide with objects as they move through the world. All we need to do is add the physics library and add the physics attributes to an object attached to the player:

```html
<a-entity id="cameraRig"
              movement-controls="fly: true"
              position="0 10 30"
              geometry="primitive: cylinder; height: 1; radius: 0.8"
              visible="false"
              ammo-body="type: kinematic;"
              ammo-shape="type: cylinder"
              >
  <a-entity camera position="0 1.6 0" look-controls></a-entity>
</a-entity>
```

[Take a look at this example where you can see the code in use, and destroy a big tower and watch it collapse, it's quite satisfying...](https://mimicproject.com/code/cd910122-9552-2fe2-fbdb-35a46b8ab435)

[[[https://github.com/ual-cci/accellerate-immersive-framework/blob/main/images/big_tower.png|alt=big tower example]]](https://mimicproject.com/code/cd910122-9552-2fe2-fbdb-35a46b8ab435)