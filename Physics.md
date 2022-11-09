# Physics

Adding simulated physics to a 3D environment is always exciting and the Accelerate Editor has physics built into it, we just need to turn it on! First of all make a new document.

### 1. Adding a Falling Box

Open the snippet editor and select the **A-Frame Box**. In the snippet editor change the position to `0 4 -3` to raise it up a bit. Also change the rotation to something like `45 0 45` - this rotates _around_ the **X** and **Z** axes.

> This can be a little tricky to get your head round at first: rotating in the **Y** axis rotates _around_ the **Y** axis, like keeping a mug flat on a table, but rotating it. This diagram _might_ help:
>
> ![Rotation axes](https://cdn.kastatic.org/ka-perseus-images/d24dd08a0ea7aaeeaa90d84f642e12998df3ffe7.svg)

Finally change the **body** to **dynamic**. The full snippet is below:

![Falling box snippet](./images/physics_falling-box-snippet.png)

This will create a **dynamic** box which means it will behave with simulated physics. Press insert and watch your falling box fall into the scene! You can **Play / Pause** to re-run the scene.

![Falling box](./images/physics_falling-box.png)

**Dynamic** elements will interact with each other too. Try adding more primitives through the snippet editor, or in code, and create a scene of falling objects.

> ### 2. Some Tips

> #### Making changes
>
> If you forget to change the **body** type in the snippet editor, remember you can edit values in code. Just find the object in the code (maybe **auto-format** to make it easier to read) and adjust the relevant value. Or maybe make use of the **Scene Inspector**! Just look for the line which looks like this `body="type:static;"` and change it to `body="type:dynamic;"`.

> #### Colours

> You may have noticed the **color** field in the snippet editor.
>
> ![Colour field](./images/physics_colour-field.png)
>
> The colours in the Accelerate Editor are **CSS Colors** which are 140 common colors which have been given a unique name which are understood by all browsers. This makes our life easier and we can just remember colours names we like, rather than complex [hex codes](https://en.wikipedia.org/wiki/Web_colors#Hex_triplet) or [RGB values](https://en.wikipedia.org/wiki/Web_colors#Converting_RGB_to_hexadecimal). Sometimes it's worth just trying a colour name to see if it works, like **lightblue** or **hotpink** - [a full list of CSS colours is here](https://www.w3schools.com/cssref/css_colors.php). That said, if there is not a colour you like, you _can_ also use a hex code if you prefer. Try using a colour picker [like this one](https://www.google.com/search?client=firefox-b-d&q=google+color+picker), choosing a colour and copying the hex code into the colour field of a snippet - **make sure to include the hash symbol like this "#92ecf7"**.
>
> ![Colour picker](./images/physics_colour-picker.png)

> #### Randomness

> This is a good opportunity to play with the **Random** button in the snippet editor! The **Random** button will randomise the values within a reasonable range. It's an easy way to populate a scene with objects. You will need to keep and eye on the values to make sure they are not appearing below the floor, or behind the player (positive Z value). If you can't find an object you have added the **Scene Inspector** is your friend here. Open the scene inspector and zoom out by scrolling, or even change the view. You can see here that a random box was added with the position `6 5 6` which will appear behind the player. This is obvious when you choose the **Left View** or **Right View** in the scene inspector.
>
> ![Left View](./images/physics_left-view.png)

> You can move the box around as you wish to get it into a better position.

> ![Move the box](./images/physics_inspector-edits.png)

You can add physics to `.GLB` models too! Try adding a fox via the snippet editor, change the position and make it a **dynamic body**.

![Falling Scene](./images/physics_falling-scene.png)

You might notice the fox falls in a slightly odd way. Sometimes `.GLB` files will have an unusual shape to them which makes it hard for the physics engine (the thing doing the hard simulation work) to calculate the exact shape of the object. **Simulating physics is a hard thing to do and so as the scene gets bigger and more complex you will find things slowing down. So try to use physics sparingly if you are creating a complex scene.**

### 3. The Floor

It's worth looking at the floor of our scene for a second. The default document will add this for you. If you look at the code you will notice it has the keyword `floor` in there, and a body type of `static`:

```html
<a-box
  id="floor_0001"
  position="0 0 -3"
  rotation="0 0 0"
  color="lightgreen"
  width="10"
  height="1"
  depth="10"
  body="type:static;"
  grabbable="physics:true;"
  floor
></a-box>
```

These are important details and you will need to add these if you want to make other _floors_ in your scene. Of course you can do this code, or you can specify these details in the snippet editor when you add an **A-Frame Box**:

![Adding a floor](./images/physics_adding-a-floor.png)
