A-Frame is a very powerful framework for developing 3D virtual reality environments. The great thing about A-Frame is that it uses a very simple markup language to interface with it which you can type directly into a simple HTML document. 

The [_Hello World!_](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program) of A-Frame looks something like this, with the code below:

[[https://github.com/ual-cci/accellerate-immersive-framework/blob/main/images/a-frame-hello-world.png|alt=A-Frame hello world]]

```html
<!DOCTYPE html>
<html>
  <head>
    <script src="https://aframe.io/releases/1.2.0/aframe.min.js"></script>
  </head>
  <body>
    <a-scene>
      <a-box position="-1 0.5 -3" rotation="0 45 0" color="#4CC3D9"></a-box>
      <a-sphere position="0 1.25 -5" radius="1.25" color="#EF2D5E"></a-sphere>
      <a-cylinder position="1 0.75 -3" radius="0.5" height="1.5" color="#FFC65D"></a-cylinder>
      <a-plane position="0 0 -4" rotation="-90 0 0" width="4" height="4" color="#7BC8A4"></a-plane>
      <a-sky color="#ECECEC"></a-sky>
    </a-scene>
  </body>
</html>
```

If you have never done any programming or seen HTML before then this might look weird, but we'll step through the code and you'll soon see it's quite intuitive.

### 1. Importing A-Frame

```html
<head>
  <script src="https://aframe.io/releases/1.2.0/aframe.min.js"></script>
</head>
```

First inside the `<head>` of the document we are importing the A-Frame Library. The `<script>` tag tells the browser that we are importing some JavaScript code - the library itself.

### 2. The Scene

```html
<a-scene>
  ...
</a-scene>
```

All A-Frame worlds exist inside a `<a-scene>` tag, which needs to be closed with a corresponding `</a-scene>`. This is typical of all HTML. Any A-Frame code we write will be inside these tags.

### 3. Geometry

```html
<a-box position="-1 0.5 -3" rotation="0 45 0" color="#4CC3D9"></a-box>
```

> NB: It is typical in 3D graphics/games to refer to 3D shapes as _geometries_, or perhaps _meshes_.

This line of code pretty much sums up how you write A-Frame code. The main entity is declared with the opening and closing tags, in this case `<a-box  ...  ></a-box>`... we're making a box! _Inside_ the first tag are a number of _attributes_ - here with have `position`, `rotation` and `color`. The value you give to each of these depends on the attribute itself, but we'll go through these in detail and you'll start to pick up the rest.

__Position__ takes an X, Y and Z coordinate. These coordinates are _world_ coordinates and so will move your geometry around in reference to the centre of the world. Positive X is to the right, positive Y is straight up, and (perhaps slightly confusingly), _negative_ Z is away from you. So our box, with `position="-1 0.5 -3"` is a bit to the left, off the ground slightly and straight back a bit. The units are roughly equivalent to 1 metre.

__Rotation__ is in degrees (0 - 360). This again can take some getting used to, but each value in `rotation="0 45 0"` refers to the _axis_ around which to rotate. So our box is rotated 45 degrees around the Y axis (which is up and down). This is like twisting a mug while keeping flat on the table.

__Color__ takes a [hexadecimal](https://en.wikipedia.org/wiki/Hexadecimal) colour which is normally 6 digits long and starts with a __#__. There is a short form hexadecimal number which is 3 digits. If this is new to you I just recommend you search for _'hexadecimal colour picker'_ and find a tool which allows you to convert a colour into its hex code - [like this one!](https://htmlcolorcodes.com/).

You'll notice that all attributes start with the name _without quotation marks_, then an equals sign __=__, then the value _with quotation marks_ - this is a common pattern.

### 4. More Geometries

```html
<a-sphere position="0 1.25 -5" radius="1.25" color="#EF2D5E"></a-sphere>
<a-cylinder position="1 0.75 -3" radius="0.5" height="1.5" color="#FFC65D"></a-cylinder>
<a-plane position="0 0 -4" rotation="-90 0 0" width="4" height="4" color="#7BC8A4"></a-plane>
```

Hopefully the rest of these are pretty clear now! I recommend you just play around with the values and see what they do if you are unsure!

### 5. Sky

```html
<a-sky color="#ECECEC"></a-sky>
```

The sky entity is basically the background and here we are just setting it to a lovely off-white. But you can do more exciting things with the sky like wrapping a 360 image around your seen to look like a real sky or even [inside a room](https://glitch.com/edit/#!/aframe-adding-a-sky?path=index.html%3A26%3A7). We'll no doubt see that again later.

### 6. Done!

And that's pretty much it! A-Frame scenes just develop by layering on top of these same basic principles. Naturally bigger complex scenes will have more code which will look more complex but you should now be able to pick out key elements and know what to change to customise it.

---

# Task

Use [this as a starting point](https://mimicproject.com/code/02c8cb2a-43c1-0998-4f1b-fa6d6b353b5e) and try changing the colour; moving the box around; adding some other geometries; adding a sky; and whatever else!

[[https://github.com/ual-cci/accellerate-immersive-framework/blob/main/images/super-simple.png|alt=super simple a-frame setup]]

If you're feeling confident checkout the [A-Frame documentation for geometry](https://aframe.io/docs/1.2.0/components/geometry.html) and see if there are some other basic geometries you could add.

> We will give you a number of Mimic projects as starting points throughout these guides. To save a version to your own profile you can edit and save, you'll need to "__fork__" the project on Mimic, which just means saving your own version. To do that first click on the _gear_ in the menu bar, and then click _fork_:

[[https://github.com/ual-cci/accellerate-immersive-framework/blob/main/images/gear.png|alt=how to fork a project]]

[[https://github.com/ual-cci/accellerate-immersive-framework/blob/main/images/fork-a-project.png|alt=how to fork a project]]