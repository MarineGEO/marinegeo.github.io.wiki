# Blog Posts

New blog posts can be created by adding a markdown file in `_posts`. Filenames should start with the date (YYYY-MM-DD).

## YAML

### `layout` (required)
Blog posts should use the `post` layout.

#### `title` (required)
Name of the page that will be rendered in a large font at top of the page.

#### `subtitle` (optional)
Subtitle will be rendered in a slightly smaller font below the page title.

#### `tags` (optional)
List of terms to use as tags for the post. Jekyll automatically indexs all blog post by tags at [marinegeo.github.io/tags](https://marinegeo.github.io/tags)

#### `comments` (optional)
Include a  comment section on the page. Default for blog posts is to include it on every post. To turn it off for a specific post set comments to `false`. See section about Disqus for configuration options.

### Example

```
---
layout: post
title: blog post title
subtitle: blog subtitle
tags: [code, example, snippet]
---

Some **markdown** here
```
![example blog post](img/exampleBlog.png)

### Disqus
Disqus runs the comment section for the site. Credentials for the account are stored in MarineGEO keepass.
