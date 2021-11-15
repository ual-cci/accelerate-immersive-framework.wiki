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

If you're not much of a 3D modeller (like me), there are some very handy online resources where you can grab 3D models kindly provided by artists for free. [SketchFab](https://sketchfab.com/) is a great online resource - on there I found [this great pack of low-poly trees](https://sketchfab.com/3d-models/low-poly-trees-51cae4a194344e8bbfbd0a4cff205f76):

[[https://github.com/ual-cci/accellerate-immersive-framework/blob/main/images/sketchfab-trees.png|alt=Low poly trees on sketchfab]]

Next I imported the GLTF file into [Blender](https://www.blender.org/) (an amazing piece of open source, _free_ 3D modelling software) and copied/scaled/moved the trees around to compose a scene. I won't go into the details of this, there are plenty of guides out there on learning Blender and with some basic commands you can get by manipulating models found online:

[[https://github.com/ual-cci/accellerate-immersive-framework/blob/main/images/trees-in-blender.png|alt=Composing a scene in Blender]]

I then exported this scene as a __GLB__ file. I chose a __GLB__ file rather than a __GLTF__ as a GLB has all the textures baked in and so you only need one file. There are a few ways to import a 3D model, but the easiest is the following line inside your `<a-scene></a-scene>` tags:

```html
<a-gltf-model src="my-scene.glb"></a-gltf-model>
```

A GLTF and a GLB are related formats, so we can use A-Frame's `<a-gltf-model>` tags. When we open this scene now you'll see our own trees as well as the tree provided by A-Frame Environment Component:

[[https://github.com/ual-cci/accellerate-immersive-framework/blob/main/images/tree-scene.png|alt=A tree GLB in A-Frame]]