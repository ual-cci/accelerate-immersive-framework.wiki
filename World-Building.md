World building is a big part of what these 3D and virtual reality frameworks offer. In the hands of an inventive artist or 3D designer really exciting things can be done without much code at all. This guide will hopefully show you some foundational things to know which can add a lot to your scene.

### 1. An Environment in One Line

There is a really amazing A-Frame addon called [A-Frame Environment Component](https://github.com/supermedium/aframe-environment-component) which allows you to immediately add a 3D environment to your scene. This is really handy and _really_ easy. First we need to include the library by adding the following line inside your documents `<head></head>` tag:

```html
<script src="https://unpkg.com/aframe-environment-component@1.2.0/dist/aframe-environment-component.min.js"></script>
```

Now to add an environment to your scene just drop in the following line inside your `<a-scene></a-scene>` tags:

```html
<a-entity environment="preset: forest"></a-entity>
```

This will give you the following scene:

[[https://github.com/ual-cci/accellerate-immersive-framework/blob/main/images/tree-environment.png|alt=A-Frame Environment Component - trees]]

There are plenty of scenes try out which come as part of the addon, and plenty of other parameters you can tweak to make - [see the A-Frame Environment Docs here.](https://github.com/supermedium/aframe-environment-component)

### 2. Add Some 3D Models

