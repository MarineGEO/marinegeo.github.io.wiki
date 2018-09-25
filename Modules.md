Modules are the base unit for organizing protocols on MarineGEO.github.io. A module should be a self contained page that packages up all of the relevant info about a project, experiment or a protocol. The following sections detail the information that needs to be included in each of the module pages.

# Creating a new module
New modules need to be saved as markdown files (.md) with proper YAML front matter. The markdown file should be saved under the collection `_project-modules/`. Note: the name of the markdown file will be the URL for the module so avoid any symbols or spaces. Use single dashes `-` instead of spaces.

# YAML 
The front matter (YAML) is a special block that is processed by jekyll to render the page with the correct layout and page variables. It must be the first thing in the file and set between triple-dashed lines.

```
---
layout: project
title: Squidpops
thumbnail: /img/icons/squidpop-fish3.png
editbutton: true
links:
  - path: /assets/squidpops/MarineGEO_squidpop_field_data_sheet_V20180802.pdf
    name: Squidpop Field Data Sheet
    icon: save_alt
---
```

### `layout` (required)


### `title` (optional)
Name of the page that will be rendered in a large font at top of the page

### `thumbnail` (optional)
Path to the image to use as a link for module. Use `/img/icons/MarineGEO_logo.png` as the default. See blog post describing how to make the icon links from images.

### `editbutton` (optional)
Boolean: if `true` includes a button with a link to edit the page on github. Default is `false`. 

### `links` (optional)
Creates the quick start box on the page with links to resources and downloads. If no links are defined, then the default is that the box does not show up on the page. Each link/resource should be it's own separate bullet with the `path`, `name`, and `icon` set.

#### `path`
The relative path or URL to the item. This can be a local asset (something uploaded to marinegeo.github.io) or a link to an external site.

#### `name`
The name to display for the link.

#### `icon`
[Material Icons](https://material.io/tools/icons/?style=baseline) symbol. Commonly used ones are `save_alt`, `link`, and `videocam`.


## Sections

```
## Purpose
## Measured parameters
## Requirements
## Methods
## Data curation      
## Selected literature
```

