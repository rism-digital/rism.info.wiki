## Structure

The content of the website is entirely stored in this GitHub repository. This includes a complete history of all the changes.

### Pages

Pages of the website are stored directly in the repository at the root level (e.g. `home.en.md`, or `community.en.md`) or in sub-directories (e.g., `community/muscat.en.md`). Most pages are in Markdown, with a `.md` extension. See [[Translations]] for more information about it.

Usually, there is one file per language (e.g., `home.en.md` for the English version, and `home.de.md` for the German one). See [[Translations]] for more information about it.

### News

All the news are store in the [`_posts`](../tree/staging/_posts) directory. The news are organized by language (`en`, `de`, `fr`) and grouped by year-month (`2020-12`). Each news is one Markdown file. See [[News]] from more details about the organization of the News.

### Resources

All resource files (images, pdf) are stored the [`images`](../tree/staging/images) and [`resources`](../tree/staging/resources) directories. It is recommended to keep a directory structure mapping the one of the pages using or referring resource files. For example, images in the `community` pages are to be stored in a `images/community` directory. 

News images are stored in `images/news` and grouped be year-month (`2020-12`).

#### Resources migrated from the old website

Images and resources migrated from the old website are in `resources-old-website`. Images of the news of the old website are in `images/news-old-webiste`. No new additional files should be added in these directories.

### Other files

The [`_data`](../tree/staging/_data) directory contains various configuration files:
* the `navigation.yml` file stores the top-level menu bar of the website 
* the `locales.yml` file stores some translations
* the `categories.yml` file stores the news categories and their translations
* all other `*.yml` files store submenus to be displayed as a sidebar

The [`_includes/sidepanels`](../tree/staging/_includes/sidepanels) directory contains the files for the sidepanels to be displayed on corresponding layout template (e.g., `organisation`, `publicationes`).

## Syntax

### Markdown

Most of the content of the website is in Markdown. Checkout the [Markdown Cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet) for a good introduction to the syntax.

### Jekyll

The site generator is [Jekyll](https://jekyllrb.com/), which compile the content of this repository into the website. File to be processed by Jekyll include a front matter delimited with `---`. It typically looks like:
```yaml
---
title: RISM
layout: home-rism-info
lang: en
permalink: /index.html
---
```
The items of the front matter are:
* `title:` the title of the page in the language of the page
* `layout:` the layout template for that page, typically corresponding to the section (e.g., `community`, `publications`)
* `lang:` the language of the page
* `permalink:` the url for the page, always to be given *without* the language prefix. That is, the value `/index.html` with yield the page `https://www.rism.info/index.html` for `en` (because it is the default language of the website) and `https://www.rism.info/de/index.html` if the language is `de`.

#### Additional templates

In addition to Markdown, we use a couple of additional templates. One of them is `image` for showing small images at the top left or top right of a text paragraph. It should be called with:
```markdown
{% image file="/path/to/the/image.png" pos="right" %}

The Editorial Center (Zentralredaktion) is the contact point for participants [...]
```
This need to be placed before the paragraph, and will yield the following layout:

![image](https://user-images.githubusercontent.com/689412/101348843-a03f1e00-388c-11eb-9cd7-e88e4b2ff2a9.png)

#### Blank links

In some cases, it is desirable to open links in a new window. For this you need to append `{:target="_blank"}` to the Markdown link. This means:
```markdown
This [link](http://example.com){:target="_blank"} will open in a new window.
```

## Workflow

The management of the website makes use of branches - see [here](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/about-branches) for an introduction on branches in Git and GitHub.

The default branch is `staging`, which is the branch were all the editing is gathered before their publications. The website for the `staging` branch is built every time a change is made to the content in that branch and published under `https://stage.rism.info`. Updating the website takes a couple of minutes and can be follow under the [Actions](https://github.com/rism-digital/rism.info/actions) of the repository. Since this is meant to be accessible only for review, the access to this website is password protected.

Once the content of the `staging` branch is ready to be published, the branch is *merged* into  the `master` branch, which holds to content of the website published under `https://www.rism.info`. The merge triggers the website to be updated.

### Editing and Pull Requests

When the content of the website is edited, this is expected to happen in a separate branch, which will gather the different editing steps a user is making for the modification. Once this is complete, the branch can be *merged* into the `staging` branch:

![image](https://user-images.githubusercontent.com/689412/101352530-96201e00-3892-11eb-8bb1-91df67380bd9.png)

### Switching Branches on GitHub 

When browsing the repository, you can select a branch to navigate and eventually to edit. By default, the `staging` branch is selected.

![image](https://user-images.githubusercontent.com/689412/101351489-f2823e00-3890-11eb-9c32-25f65be65a69.png)

