
Instructions for adding and editing content on [marinegeo.github.io](https://marinegeo.github.io/).

![home](img/homepage.png)

## Overview

[Marinegeo.github.io](https://marinegeo.github.io/) is a [jekyll](https://jekyllrb.com/) website hosted for free on [github pages](https://pages.github.com/). Content for the site is written in markdown which jekyll converts into rendered html using the preconfigured templates. Git commits to the master branch of this repository are hosted on github pages. Automated builds using Travis-CI ([![Build Status](https://travis-ci.com/MarineGEO/marinegeo.github.io.svg?branch=master)](https://travis-ci.com/MarineGEO/marinegeo.github.io)) checks for broken links and missing images.

The fundamental unit of the site is a module page (`_project-modules`). A module is a package that includes a protocol, a field data sheet, and an standardized excel data entry template built using the [MarinegeoTemplateBuilder python package](https://github.com/MarineGEO/MarineGEO-template-builder). Modules can be grouped together into a collection (`_module-groups`) based on characteristics such as habitat. A module can belong to more than one collection groups.

  - [Modules](Modules)
  - [Collection Groups](Groups)

## Resources

* [Jekyll Cheat Sheet](https://learn.cloudcannon.com/jekyll-cheat-sheet/)
* [Markdown Reference Sheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
* [Beautiful Jekyll theme](https://github.com/daattali/beautiful-jekyll#readme)
