**Content**

- [`cam.py`](#campy)
- [`cad.py`](#cadpy)
- [`Kokompe`](#kokompe)
- [`Fab Modules`](#fab-modules)
- [`mods`](#mods)
- [Related projects](#related-projects)

> This section is a summary of the [first 15 minutes of this video](https://vimeopro.com/academany/fab-2019/video/320050289).

`mods` is the most recent member of a line of tools developed initially for the Fab Lab network to bridge the gap between the numerous file formats used in digital fabrication and the machines that may or may not understand those file formats. It then gradually grew into a more capable tool. Here is a brief run-through of how `mods` came to be:

@CONFIRM: Dates and names in the following sections.

### `cam.py`

  - _Year:_ 2003
  - _By:_ Neil Gershenfeld
  - _Language:_ Python
  - _Description:_ Built as a CAM tool to help getting a file of a certain format to a machine that did not support it.
  - _Links:_ [source](http://fab.cba.mit.edu/classes/863.03/topics/machining/nc/cam.py)

### `cad.py`

  - _Year:_ 2007
  - _By:_ Neil Gershenfeld
  - _Language:_ Python
  - _Description:_ The tool provided simple geometry representation, meaning it was possible to work with designs and not just deal with files. The main shortcoming of cad.py was that it was a preset program when there was a desire to build workflows combining its capabilities in multiple ways.
  - _Links:_ @CONFIRM: No link to original cad.py. The closest we have is at the very bottom of [this page](http://makeyourbot.wikidot.com/cad-py).

### `Kokompe`

  - _Year:_ 2014
  - _By:_ Matt Keeter
  - _Language:_ C
  - _Description:_ `Kokompe` broke down the original code into lots of smaller programs which can be combined to make different workflows. The program was compiled C code, requiring a fairly complex configuration to be able to build it, which is non-trivial for many users. The tool is no longer maintained even if some Fab Labs are still using it.
  - _Links:_ [website](http://kokompe.cba.mit.edu/)

### `Fab Modules`

  - _Year:_ 2015
  - _By:_ Neil Gershenfeld
  - _Language:_ JavaScript
  - _Description:_ This tool did what `Kokampe` did but in JavaScript, allowing it to be run in the browser. Still, it had set workflows, so if you wanted to change anything, you had to reconfigure those files on the server side, which was possible but posed a very high barrier. It is still up and functional, but it is no longer recommended for use.
  - _Links:_ [app](http://fabmodules.org/), [source](https://github.com/FabModules/fabmodules.github.io)

### `mods`

  - _Year:_ 2017
  - _By:_ Neil Gershenfeld
  - _Language:_ JavaScript
  - _Description:_ Builds on everything before it but puts the modules on the client side, making it easy to edit the modules in the browser and also to run a fully offline instance. It is currently the latest tool of the chain and is the one recommended for use.
  - _Links:_ [app](http://mods.cba.mit.edu/), [source](https://gitlab.cba.mit.edu/pub/mods/tree/master)

### Related projects

- [SquidWorks](https://gitlab.cba.mit.edu/squidworks/squidworks), [Cuttlefish](https://gitlab.cba.mit.edu/squidworks/cuttlefish), [Ponyo](https://gitlab.cba.mit.edu/squidworks/ponyo) by Jake Read (2019)
- [kokopelli](https://github.com/mkeeter/kokopelli) by Matt Keeter (2013)