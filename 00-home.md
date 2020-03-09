# Mods

## About

[Mods](http://mods.cba.mit.edu) is a software tool developed by MIT's Center for Bits and Atoms (CBA) to help build digital fabrication workflows in a modular way. It focuses primarily on machines available in [FabLabs](https://fablabs.io), such as laser cutters, vinyl cutters, and CNC mills. It is also one of the tools featured throughout the [How to Make (Almost) Anything](http://fab.cba.mit.edu/classes/MAS.863/) course and [FabAcademy](http://fabacademy.org/).

You can use mods, for example, to take a digital design in one file format, convert it into another, apply an algorithm to generate code that a machine can understand, and then send that code directly to a connected instance of that machine. These steps are each managed independently and can be mixed and matched to get an endless number of workflows.

![](docs/images/hero.png)

Mods rhymes with _pods_ and is usually spelled with a lowercase _m_ unless at the beginning of a sentence. The name is a hint at the tool's emphasis on modular architecture.

## Documentation

- [History](docs/01-history.md)
    - cam.py
    - cad.py
    - Kokompe
    - Fab Modules
    - Mods
    - Related projects
- [Setup](docs/02-setup.md)
    - Serving locally
    - Special scripts
    - Troubleshooting
- [Tutorial: Mods 101](docs/03-mods-101.md)
    - Navigating around
    - Hello, World!
- [Tutorial: Practical Applications](docs/04-practical-applications.md)
    - PCB milling
- [Tutorial: Extending mods](docs/05-extending-mods.md)
    - The mods repo
    - Anatomy of a "mod"
    - Example: Color slider

## Notes for the authors

- TODO

    - bugs
       - pan after window return
    - processes
        - three-axis finish cut
        - FDM slicer
    - editing
        - subgraph copy paste
        - nested module graphs
    - ui
        - collapse nodes
        - refactor for skinning
    - Cross-Origin Resource Sharing
    - formats
        - HPGL input
        - SVG export
        - DXF export
    - ...

## License

Neil Gershenfeld 
(c) Massachusetts Institute of Technology 2020

This work may be reproduced, modified, distributed, performed, and displayed for any purpose, but must acknowledge the mods project. Copyright is retained and must be preserved. The work is provided as is; no warranty is provided, and users accept all liability.