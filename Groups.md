Groups are collections of modules that need to be lumped together. A common use case for creating a module group is to associate all modules for a given habitat. A module can belong to more than one group.



## `_module-groups`

Groups are defined in the `_module-groups` jekyll collection. Each group is a markdown (`.md`) file. The name of the markdown file will become the URL. Don't use any symbols in the file name and use dashes `-` in the place of spaces.

**Note**: jekyll does not render items in the jekyll collection that begin with an underscore (`_`). During development several habitat module group pages were created and then renamed with an underscore so they would no appear on the live website.

When creating a new module group, it is also recommended to create an asset folder using the same name. The folder should be created under `assets/` and used to save any embedded images or document links.

## Page configuration

### YAML
The front matter (YAML) is a special block that is processed by jekyll to render the page with the correct layout and page variables. It must be the first thing in the file and set between triple-dashed lines.

#### `layout` (required)
All module group pages use the `group` layout. The group layout is a modified version of the `project` layout that includes a core/recommended table at the beginning of the page.

#### `title` (required)
Name of the page that will be rendered in a large font at top of the page.

#### `subtitle` (optional)
Subtitle will be rendered in a slightly smaller font below the page title.

#### `modules` (required)
List of module paths to associate with this group. Modules are split into two groups: core and recommended. Each  path to the module should start with a forward slash `/` and should be relative to the base path such as `/modules/seagrass-density`. Additional module information used in the table such as title and essential ocean variable (eov) are pulled from the YAML parameters defined in respective module's markdown file.

### `editbutton` (optional)
Boolean: if `true` includes a button with a link to edit the page on github. Default is `false`.

![edit buttom](img/edit-button.png)

#### quick start `links` (optional)
Creates the quick start box on the page with links to resources and downloads. If no links are defined, then the box does not show up on the page. Quick start box can contain multiple links. Each link/resource should be it's own separate bullet with the `path`, `name`, and `icon` defined.

![quick start box](img/quick-start-box.png)

#### `path`
The relative path or URL to the item. This can be a local asset (something uploaded to marinegeo.github.io) or a link to an external site. Local assets should be saved in the respective asset folder that matches the page filename. Local assets (any link in quick start without http/https) should be saved under `/assets{{page.url}}/{{link.path}}`.

#### `name`
The name to display for the link.

#### `icon`
[Material Icons](https://material.io/tools/icons/?style=baseline) symbol. Commonly used ones are `save_alt`, `link`, and `videocam`.

![material-icons](img/material-icons.png)

### `version` (optional)
Optional "beta version" ribbon on the quick start box. If no version is provided then the default behavior is to add the beta ribbon. Setting the version parameter to `released` will remove the "beta" ribbon from the quick start box.

![beta ribbon](img/beta-ribbon.png)


## Example
```
---
layout: group
title: Example title
subtitle: example subtitle
modules:
  core:
    - /modules/seagrass-density
    - /modules/seagrass-shoots
  recommended:
    - /modules/fish-seines
    - /modules/seagrass-organic-matter
editbutton: true
version: released
links:
  - path: ExampleAssest.pdf
    name: Example File to Download
    icon: save_alt
---

# Markdown content here
blah blah blah
```

![example group page](img/example-module-group.png)


## Adding Link to the Navbar
In `_config`, add the new group as a new bullet under the habitat in navbar-links. The YAML key will be the text that show up as the link and the value should be the path to the module group. The path to the module group can either be the html extension ("segrass.html") or the path with out the extension ("segrass"). Providing the path to the markdown page itself does not work correctly.  

```
# List of links in the navigation bar
navbar-links:
  Home: ""
  Habitats:
    - All: "modules.html"
    - Seagrass: seagrass
    - Name: "example.html"
```
