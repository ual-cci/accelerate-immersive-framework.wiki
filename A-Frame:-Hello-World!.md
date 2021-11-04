A-Frame is a very powerful framework for developing 3D virtual reality environments. The great thing about A-Frame is that it uses a very simple markup language to interface with it which you can type directly into a simple HTML document. 

The [_Hello World!_](https://en.wikipedia.org/wiki/%22Hello,_World!%22_program) of A-Frame looks something like this:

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

