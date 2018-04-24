Refs URL : http://downloads.ec-cube.net/manual/v3/plugin.pdf

# Table of contents.

1. Plugin Architecture
    1. Overview
    2. Common hook point
    3. Individual hook point
2. What you can do with a plugin
3. Plugin create method
    1. Plugin creating proces
    2. File structure
    3. Packaging
    4. Naming convention
4. Make a plugin
    1. Plugin basic setting
    2. Plugin manager
    3. Create new page
    4. Modification and expansion of existing functions
        1. Expanding form
        2. Expanding template
        3. Expanding html content
        4. Adding admin screen menu
        5. If you want expanding purchase finish process.
5. Plugin Management
    1. Handler and Priority
    2. Creating method of Plugin setting screen
    3. License
6. Reference Site

___________

## 1. Plugin architecture

### Summary
[[images/silex_intro.PNG]]

`EC-CUBE3` uses Silex based on Symfony 2 Component as framework.
Therefore, internal process that process request and until return response will execute according to Life Cycle of Symfony 2 Http Kernel.
In Http Kernel, there is a mechanism called `event` that allows process is inserted at each step.


[[images/http_kernel_life_cycle.PNG]]
