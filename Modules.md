Modules are the base unit for organizing protocols on MarineGEO.github.io. A module should be a self contained page that packages up all of the relevant info about a project or experiment. The following sections detail the information that needs to be included in each of the module pages.

## Creating a new module in `_project-modules`
New modules need to be saved as markdown files (.md) with proper YAML front matter. The markdown file should be saved under the jekyll collection `_project-modules/`.

**Note**: the name of the markdown file will be the URL for the module so avoid any symbols or spaces. Use single dashes `-` instead of spaces. Any module that starts with an underscore `_` won't be rendered which is useful for creating drafts.

When creating a new module group, it is also recommended to create an asset folder using the same name. The folder should be created under `assets/modules/` and used to save any embedded images or document links.

## YAML
The front matter (YAML) is a special block that is processed by jekyll to render the page with the correct layout and page variables. It must be the first thing in the file and set between triple-dashed lines.

## Page configuration

### `layout` (required)
All modules should use the `project` jekyll layout.

### `title` (optional)
Name of the page that will be rendered in a large font at top of the page

#### `subtitle` (optional)
Subtitle will be rendered in a slightly smaller font below the page title.

### `thumbnail` (optional)
Image to use as a link for module. The image should be saved in the appropriate assets folder for the module. If no image path is provided, the page will use the marineGEO logo. See blog post describing how to make the icon links from images. The image to use for the icon should have a transparent background. The background color is set in the jekyll layout using css. The thumbnail image is used for the shortcuts on the module groups pages as well as the center icon in the navbar on the module page.

### `editbutton` (optional)
Boolean: if `true` includes a button with a link to edit the page on github. Default is `false`.

![edit buttom](img/edit-button.png)


### quick start `links` (optional)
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

### `modules` (depreciated)

## Example

```
---
layout: project
title: Example title
subtitle: the subtitle
editbutton: true
version: released
links:
  - path: local_asset.pdf # this should be in assets/modules/example/
    name: local file to download
    icon: save_alt
  - path: http://www.example.com # external links must start with http or https
    name: link to external file or website
    icon: link
---

# heading 1
## heading 2

Some *text* **in** ~~markdown~~ `.md`
```

![example module](img/example-module.png)
