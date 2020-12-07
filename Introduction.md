## Structure of the Repository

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

The [`_includes/sidepanels`](../tree/staging/_includes/sidepanels) directory contains the files for the sidepanels to be displayed on corresponding layouts (e.g., `organisation`, `publicationes`)
