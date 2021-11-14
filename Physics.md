There are numerous addons for A-Frame, generally from the A-Frame community, which allow you to add all sorts of features to A-Frame. In this walkthrough we'll look at adding physics to our A-Frame scene, and in doing so how to use these A-Frame addons.

---

# 1. Adding the Physics Engine

We are going to use an addon called [AFrame-Physics-System](https://github.com/n5ro/aframe-physics-system). Using addons in A-Frame is easy and follows along with the general A-Frame working method. Generally the addon exists as a seperate JavaScript file which you can either download and add locally on your machine, or you can often find a link for the addon hosted online somewhere. In our case we are going to add the physics engine using the following line inside our documents `<head></head>` tags:

```html
<script src="https://cdn.jsdelivr.net/gh/n5ro/aframe-physics-system@v4.0.1/dist/aframe-physics-system.min.js"></script>
```

Simple as that! This gives us access to all sorts of physics fun. When using links to addons online, as we are here, it's always worth going to the original source and making sure you have an up-to-date version - or at least the version which is compatible with the version of A-Frame you're using. Not normally something you'll need to worry about, but can sometimes cause an issue. We are trying to use the latest versions of everything in these guides.

Technically, as it stands, the physics engine doesn't really have an engine. We need to also include [Ammo.js](https://github.com/kripken/ammo.js/) which is the part which does all the optimised maths. This is also an easy one-line import:

```html
<script src="https://mixedreality.mozilla.org/ammo.js/builds/ammo.wasm.js"></script>
```