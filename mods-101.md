**Content**

- [Navigating around](#navigating-around)
- [Hello, World!](#hello-World)

`mods` is all about making complex workflows _(programs)_ from simpler building blocks _(modules)_. As you would expect, each of these modules would ideally do one specific task by receiving inputs, doing some processing, and then passing on the results. These modules can be combined in an unlimited number of ways to form more complex programs.

The best way to get to know a tool is to tinker with it. Open [`mods`](http://mods.cba.mit.edu/) in the browser and follow along.

### Navigating around

`mods` has a very simple user interface, though it can be tricky to navigate at first.

#### Basic controls

- _Click and drag_ to pan around the canvas.
- _Scroll_ to zoom in and out (where the cursor is).
- _Right-click_ in a blank spot to open the context menu.
- _Right-click and drag_ to select multiple modules (kind of a hidden feature).

It's also a good idea to keep an eye on the message box next to the logo at the top left.

#### Context menu

- This menu can be thought of as the equivalent of the _"File, Edit, View, ..., Help"_ set of menus we usually expect to see at the top of desktop applications.
- You can click an item in the menu to drill down or click anywhere outside the menu to close it.
- Sub-menus:
    - `modules` and `programs`: Think of these as a "File" menu, where you can open and save things from the server, locally, or remotely. More on this later.
    - `edit` allows for cut, copy, and paste. These features are not yet implemented.
    - `options` is much like a "Help" menu, with links to view the full list of files making up `mods` and its Github repo.

#### Interacting with modules

- Right-click somewhere, choose `modules` then `open server module`. Here you can see the full catalog of pre-existing modules at your disposal. Pick a random module to add it to the canvas. You can move it around by its title. You can edit its code (more in _[Extending `mods`](Extending-mods)_), and you can delete it.

- Add another random module. If you click once on one of its outputs then once on one of the inputs of the other module, the two will be connected. You can remove that connection by doing exactly the same (click once on each end).

- A given input or output can be part of any number of connections, even ones that don't make sense, such as connecting an output to itself or to another output.

- You can move around multiple modules at a time by right-clicking somewhere empty and dragging over the titles of the modules you wish to select, which will then turn bold. Click and drag one of them and all the others will follow.

### Hello, World!

Okay. Let's do something more fun now.

_(See the image at the bottom whenever the text gets confusing.)_

1. In a new `mods` canvas, add two `ui / slider` modules and set the `max` value to, say, `63`.

2. Add a `string / format` module, connect each of its inputs to the output of each slider, and replace the content of the `expression` field with `parseInt(mod.var1) + parseInt(mod.var2)`. Don't pay much attention to how this expression is constructed, but you can probably guess that it will be adding two things together.

3. Now try to move the sliders around and you should see the sum of the two integer values. Isn't that cool? _(You have to move each slider at least once to see the expected result. See [Extending `mods`](Extending-mods) if you're curious why this happens.)_

We could stop here, but let's keep going.

4. Add a `ui / bar graph` and connect it to the existing `string / format`. Make sure to change its `max` value to `127`.

5. Add a `character / convert`. Now that looks scary! It's not. Connect the output of `string / format` to the `decimal` input. Move the sliders and you can see some interesting values show up.

6. To draw attention to the results you probably like the most, let's add two `ui / label` modules and connect them to the `ascii` and `binary` outputs. Go ahead and move around the sliders.

![](images/hello-world.png)

Not too shabby, huh?

If you like what you've built and want to save it for later, right-click and choose `programs` then `save local program`. Nothing will happen, of course. You have to find your way back to the `mods` (well, CBA) icon that was at the top left when you first started `mods`. You will now see a text box where you can specify the name of a file that will download once you hit enter. Do that and you'll get a text file you can load up next time by right-clicking and choosing `programs` then `load local program`. Or you can even add it to the catalog of server programs (yes, _[Extending `mods`](Extending-mods)_ talks about that, too).

Speaking of server programs, it's about time we took a look at some _[Practical Applications](Practical-Applications)_ where `mods` truly shines beyond this fun but not-so-useful workflow.