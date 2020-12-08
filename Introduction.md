## Structure

The content of the website is entirely stored in this GitHub repository. This includes all source files, image files, and a complete history of all the changes.

### Pages

Pages of the website are stored directly in the repository at the root level (e.g. [`home.en.md`](../tree/home.en.md`), or [`community.en.md`](../tree/community.en.md)) or in sub-directories (e.g., [`community/muscat.en.md`](../tree/community.muscat.en.md)). There is one page in the root level for each section of the website, and for sections that have additional sub-pages, one directory per section. Same applies for sub-sections

Most pages are in Markdown, with a `.md` extension. See [syntax](#syntax) below for more information about it.

Usually, there is one file per language (e.g., `home.en.md` for the English version, and `home.de.md` for the German one). See [translations](#translations) below for more information about it.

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

## Translations

The website is multi-lingual. The default language in English, with German and French as other possible languages. This means that for every url (e.g., `permalink` in the front matter), the page will exist as is for the English, and under a prefix `/xx` for a translation (respectively `de` or `fr`).

For example, the page `publications.en.md` and `publications.de.md` are accessible under [(https://www.rism.info/publications.html](https://stage.rism.info/publications.html) for the first one (English) and under [(https://www.rism.info/de/publications.html](https://stage.rism.info/de/publications.html) for the second (German).

If a translation is not available, the English is used as fallback. For example, the page [(https://www.rism.info/fr/publications.html](https://stage.rism.info/fr/publications.html) show the English version because no `publications.fr.md` page exsits. However, the will user remain in the French part of the website when he will navigate further.

### Links

Links referring to other pages in the website are translated automatically and no language prefix should be inserted. For example, in `publications.de.md`, the link to the `/de/community/sigla.html` page is simply given by `[link](/community/sigla.html)`, and the `/de` prefix will be added automatically be the site generator.

If there is a need, for some reasons, to have a link **not** translated, then a space `' '` should be added before the link value: `[link]( /community/sigla.html)`