**Content**

- [The mods repo](#the-mods-repo)
- [Anatomy of a "mod"](#anatomy-of-a-mod)
- [Example: Color slider](#example-color-slider)

> **Heads-up!** This tutorial requires basic programming knowledge.

The power of `mods` lies in its flexibility and extensibility. There comes a point where you want to get even more out of it, and with only a little bit of coding, you can go a long way.

We will now take a look at how the `mods` repo is structured and how a module is built. But before we do, let's talk about that `edit` button you see under the title of each module:

1. Even though it is possible to edit modules in the browser if you click the `edit` button, it is much more convenient to set up a local instance and edit files in a proper text editor. We will also need access to the file structure, so take a minute to set up a [local instance](Setup) if you haven't already.

2. If you click `edit` for a module, you will see a button saying `reload from server` at the top left. We _will_ use this nice button to update a module after we have edited it locally without having to reload the whole browser tab or add/remove/connect the same module over and over again. Keep this tip in mind for later.

### The mods repo

- The `mods` "shell" itself can be found in `js/mods.js`. This is the foundation of the entire web app.

- `js` has other scripts, the most note-worthy of which are those for serial and device servers.

- `modules` and `programs` can have files organized in any number of sub-directories, which is then reflected in the lists shown in the context menu. The folder structure is captured in an `index.js` file found in each directory.

- To keep `modules/index.js` and `programs/index.js` updated, run `./make` from the root of the repo after making any file/folder changes (adding, removing, renaming, restructuring). The script also regenerates `files.html` on the root level listing the entire structure of the repo, which is accessible from the UI through `context menu > options > view files`.

- A module is a Javascript closure. You can modify and create modules by directly manipulating those files.

- A program is a JSON object. While it is theoretically possible to create programs entirely through code, it is impractical given its human-unreadable format (take a look at a program and judge for yourself). A better approach is to create a program in the browser, save it, then copy it over to the programs directory.

- Both module and program files require no file extensions.

- `test` has files of various formats as sample test data for you to use.

- @TODO: investigate `py`, `scripts`

### Anatomy of a "mod"

Here is an overview of the different blocks making up a module:


- **`module globals`**
    
    @TODO: investigate

    ```
    var mod = {}
    ```

- **`name`**

    Set the name showing up in the title bar of the module itself. Spaces are okay.

    ```
    var name = 'some module'
    ```

- **`initialization`**

    Code to be run upon the initialization of a module, i.e. insertion of a module into the canvas. Typically used to set default values for settings and variables.

    ```
    var init = function() {
    }
    ```

- **`inputs`**

    Declare inputs. Each input will take:

    - `name`: Simply a variable name referring to the an input object, e.g. `input` in the code block below.
    - `type`: The data type expected, e.g. `object`. IMPORTANT: This does not really enforce any data types but only shows up in the UI as a label to help users. You can enter any value.
    - `event`: The function triggered when an input value is received/updated. The input value itself is accessible in `evt.detail`.

    ```
    var inputs = {
      input:{type:'object',
        event:function(evt){
        }
      }
    }
    ```

- **`outputs`**
    
    Declare outputs. Each output will take properties similar an input. The primary difference is that the event function:
        - is not triggered automatically by `mods` but has to be invoked by the module itself at some point.
        - is not by default passed any argument unless you define it as such.

    ```
    var outputs = {
      output:{type:'object',
        event:function(){
        }
      }
    }
    ```

- **`interface`**

    Define the user interface by injecting HTML elements with Javascript.

    Admittedly, this is a controversial approach as best-practices noramally advise against mixing business logic with presentation. The benefit, though, is that one module file would contain everything in one place. This works great in relatively small- to medium-sized codebases. _Each to their own._

    ```
    var interface = function(div){
      mod.div = div
      div.appendChild(document.createTextNode('hello world'))
    }
    ```

- **`local functions`**

    Define any functions required for the processing of inputs to turn them into outputs. You can imagine that the bulk of a given module task would live here, e.g. importing a file, generating a toolpath, or rendering 3D objects.

- **`return values`**

    Return back everything that makes up the module so `mods.js` can take care of the rest.

    ```
    return ({
      mod:mod,
      name:name,
      init:init,
      inputs:inputs,
      outputs:outputs,
      interface:interface
    })
    ```

The best way to see how all of this works is by creating a module from scratch.

### Example: Color slider

Let's pretend you need an RGB color slider. You get excited, go to `mods`, right-click, pick `modules`, pick `open server modules`, scroll all the way to bottom and pick `slider` from the `ui` section, you do that two more times, getting three sliders in total, and then you do the same and add one `color` module.

You stare at the screen and realize that there are three outputs (the type is insignificant for now) and only one input (of type `array`). You try to connect all the outputs to the same input, but nothing happens when you move the sliders.

You clearly need a way to take in those three outputs and package them into an array — a great excuse to create your first `mods` module. Well, you could modify the `color` module, but let's skip this option for the sake of learning.

![](images/color-slider.png)

1. Start by copying the file `modules/module/blank`. Keep it in the same folder for now and call it whatever you like unless you can't think of any names better than `three-to-array`.

2. With the terminal at the root of `mods`, run `./make`. Go back to `mods` in the browser, refresh, and you should now see the new module in the list of server modules. You can add it to the canvas, but you'll see that it's still an empty module that does nothing.

3. Now we're ready to edit the module to do something useful. In your preferred text editor, open the file and start changing the name of the module. It is good practice to have this name match the actual file name, but it doesn't have to.

    ```
    var name = 'three-to-array'
    ```

4. Define your first input. Let's call it `red` and give it the type `number`. Remember that the type is really just to help the user know of the expected data type and not really enforce it in any way.

    ```
    var inputs = {
      red:{type:'number',
        event:function(evt){
          mod.r = parseInt(evt.detail)
          update_values()
        }
      }
    }
    ```

    Once an input is received, we want to capture the value (available in `evt.detail`) and trigger a "processing" function. A typical way to store input _values_ (not input _objects_) and have them accessible from anywhere in the module is by using variables like `mod.something`, in this case `mod.r`.

    We will come back to `update_values()` in a bit.

5. Define the rest of the inputs in a similar fashion.

    ```
    //
    // inputs
    //
    var inputs = {
      red:{type:'number',
        event:function(evt){
          mod.r = parseInt(evt.detail)
          update_values()
        }
      }
      ,
      green:{type:'number',
        event:function(evt){
          mod.g = parseInt(evt.detail)
          update_values()
        }
      }
      ,
      blue:{type:'number',
        event:function(evt){
          mod.b = parseInt(evt.detail)
          update_values()
        }
      }
    }
    ```

6. Back to `update_values()`. This is where we will package input values in an array and send it off to the outputs. The strange way you see for triggering the output event will become clear in the next step.

    ```
    //
    // local functions
    //
    function update_values() {
      var rgb_array = [mod.r, mod.g, mod.b]
      outputs.rgb.event(rgb_array)
    }
    ```

7. Much like an input, an output takes a name, let's say `rgb`, and it should preferably have a type, in this case `array`. Unlike an input, though, the `event` is not triggered from outside the module and will not be passed an argument by default.

    The way you trigger an output event is by `outputs.output_name.event()`. In the previous step, we used `outputs.rgb.event(array)`.

    In the output `event` itself, you can do more processing before you actually notify `mods` and "submit" the output to the outside world, which you can do using `mods.output(mod,'output_name',output_value)`.

    It's okay if things seem a bit confusing. It will make much more sense if you browse more examples of existing modules and do some experimentation on your own.

    ```
    //
    // outputs
    //
    var outputs = {
      rgb:{type:'array',
        event:function(arg){
          mods.output(mod,'rgb',arg)
        }
      }
    }
    ```

8. Let's take a minute and recap how the chain of events goes. When an input of a module is connected to something and changes its value:
    - `mods` automatically triggers the corresponding input event which you yourself defined in the module.
    - In the input event, you generally want to capture the input value found in `evt.detail` and trigger a processing/local function.
    - In the processing function, you do somethings and ideally trigger the relevant output event `outputs.output_name.event()` and maybe pass it an argument.
    - In the output event you can do more processing, but you definitely want to submit the value to `mods` `mods.output(mod,'output_name',output_value)` so it can take care of things from there.

9. Now, you can go ahead and test the module. Add it to the canvas, connect the sliders and color modules. Make sure to set the `max` values on the sliders to `255` instead of just `1`. Try to move around the sliders.

    You will notice a couple of problems:

    (a) When you move one of the sliders for the first time, the values for the other sliders will default to `undefined`. The problem goes away once you move all sliders at least once.

    (b) The body of the module itself has no UI elements. It would be cool to have it display something useful.

10. To solve problem (a), we need to give default values for the inputs. This is best done in the `init` function.

    ```
    //
    // initialization
    //
    var init = function() {
      mod.r = 0;
      mod.g = 0;
      mod.b = 0;
      update_values()
    }
    ```

11. To solve problem (b), we can add some HTML elements. You should always keep the first line `mod.div = div` and append elements to it. Also, if you think you will need to access the element from another place at some point, create a mod variable for it, e.g. `mod.text`.

    ```
    //
    // interface
    //
    var interface = function(div){
      mod.div = div

      var text_element = document.createTextNode('')
      div.appendChild(text_element)
      mod.text = text_element
    }
    ```

12. One last thing before final testing: we need to update the text element value as the inputs are updated. Also as an extra, we want the width of the module itself to adjust according to the length of the text. Go back to `update_values()` and make some additions.

    ```
    //
    // local functions
    //
    function update_values() {
      var rgb_array = [mod.r, mod.g, mod.b]
      outputs.rgb.event(rgb_array)

      mod.text.nodeValue = rgb_array
      mods.fit(mod.div)
    }
    ```

13. Now we're ready to test. If all looks good, pat yourself on the back. You have just created your first `mods` mod.

    Here is the module code in its entirety for reference:
    
    ```
    //
    // closure
    //
    (function(){
      //
      // module globals
      //
      var mod = {}
      //
      // name
      //
      var name = 'three-to-array'
      //
      // initialization
      //
      var init = function() {
        mod.r = 0;
        mod.g = 0;
        mod.b = 0;
        update_values()
      }
      //
      // inputs
      //
      var inputs = {
        red:{type:'number',
          event:function(evt){
            mod.r = parseInt(evt.detail)
            update_values()
          }
        }
        ,
        green:{type:'number',
          event:function(evt){
            mod.g = parseInt(evt.detail)
            update_values()
          }
        }
        ,
        blue:{type:'number',
          event:function(evt){
            mod.b = parseInt(evt.detail)
            update_values()
          }
        }
      }
      //
      // outputs
      //
      var outputs = {
        rgb:{type:'array',
          event:function(arg){
            mods.output(mod,'rgb',arg)
          }
        }
      }
      //
      // interface
      //
      var interface = function(div){
        mod.div = div

        var text_element = document.createTextNode('')
        div.appendChild(text_element)
        mod.text = text_element
      }
      //
      // local functions
      //
      function update_values() {
        var rgb_array = [mod.r, mod.g, mod.b]
        outputs.rgb.event(rgb_array)

        mod.text.nodeValue = rgb_array
        mods.fit(mod.div)
      }

      //
      // return values
      //
      return ({
        mod:mod,
        name:name,
        init:init,
        inputs:inputs,
        outputs:outputs,
        interface:interface
      })
    }())
    ```

_Where do we go from here?_ Obviously, we've only scratched the surface. A great next step for you is to browse existing modules and see how they are built, modify them or build your own, and perhaps even submit pull to share your cool modules with the rest of the community. Always remember that the coolest things are yet to be built.