## Adding Link to the Navbar
In `_config.yml`, add the page as a new bullet under navbar-links. The YAML key will be the text that show up as the link and the value should be the path to the page.

```
navbar-links:
  Home: ""
  Habitats:
    - All: "modules.html"
    - Seagrass: "seagrass.html"
    - Coral Reefs: "coral-reefs.html"
  Projects:
    - Panamex: "projects/panamex"
  Resources:
    - Blog: "blog"
    - Standards: "standards"
    - Other Tools: "other-resources"
```
