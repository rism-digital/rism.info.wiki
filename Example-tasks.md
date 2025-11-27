## Modifying the Text of a Page

1. Locate the file in the GitHub repository

2. Open the file for editing by clicking on the pencil button

![image](https://user-images.githubusercontent.com/689412/101367407-69760180-38a6-11eb-8176-a712269c85e6.png)

3. Modify the text

4. At the bottom of the page, fill a comment that explains the step and, if necessary, provide a detailed description of the change. Select the "Create a new branch for the commit" option and give an appropriate branch name.

![image](https://user-images.githubusercontent.com/689412/101368082-05a00880-38a7-11eb-9cda-f6ae69452fa2.png)

5. Click "Propose changes"

6. Open a pull request that will submit the changes to the *staging* branch by clicking "Create pull request"

![image](https://user-images.githubusercontent.com/689412/101368573-9840a780-38a7-11eb-8ace-a43781c57324.png)


## Changing a URL
Rename the file. Make sure all translation files have exactly the same file name, otherwise the news will be duplicated. Note whether you need the date at the beginning of the file name. 

## Adding a news post

1. In the repository, go to the current month directory in `_posts/en/` and click the "Add file / Create new file" button
_For the first post of the month, create a new file within `./en` and then start the file name with `2023-01/` and the folder will be created._

![image](https://user-images.githubusercontent.com/689412/101370024-413bd200-38a9-11eb-9db1-0e7d25a6a9be.png)

2. Enter the file of the news file, starting with the date (YYYY-MM-DD) and all in lowercase and with no spaces and no quotes, and with a `.md` extension (e.g. `2023-01-07-launch-of-the-new-rism-website.md`)

*Remark : if the month directory does not exist yet, simply go one level up to `_posts/en` and give `2022-04/2022-04-07-news-file-name.md` as new file name*

3. Add the front matter following this example (including the blank line after the ---):
```markdown
---
layout: post
title: "Launch of the new RISM Website"
date: 2023-01-XX
lang: en
post: true
category: new_at_rism
image: "/images/news-old-website/csm_Bach_Grigny_Teil_2_14_caf0cc46e1.jpg"
email: 'contact@rism.info'
author: 'Name Name'
---

First line of text.

```
If no contact information:\
email: '' [those are two apostrophes] \
author: ''

*Remark: make sure there are no conflicting quotes in the title, the date matches the one in the file names, and the category is the one you want to choose.*\
Note on quotation marks:
```
"title with 'quotes' in it"
'title with "quotes" in it'
"title with \"quotes\" in it"
```

Categories are:
* electronic_resources
* events : one-time events, specific events, holidays (International Women's Day, Valentines's Day, Christmas), conferences/conference reports
* in_memoriam
* in_the_news : external announcements, X of the Year, Capital of Culture, current happenings/releases/projects
* library_collections
* musical_anniversaries : X years ago, birthdays, anniversaries of death
* new_at_rism : internship reports, spotlights on sources in RISM? 
* new_publications : books, articles, CDs, new to us, also RISM publications (annual reports, brochure)
* rediscovered
* rism_a_z : posts part of the series "RISM A to Z"
* rism_digital_center
* rism_online_catalog

4. Add the news text in Markdown after the front matter. Note that the image given in the front matter (once added) will be displayed at the beginning of the news.

5. Commit the file to a new branch as in the previous example, but do not open the pull request as this stage.

6. Go back to the repository home page and select the new branch you just created

![image](https://user-images.githubusercontent.com/689412/101371928-9bd62d80-38ab-11eb-867e-fe6239fd3041.png)

7. Go to ./images/news/2020-12/ and click "New file / Upload files"

![image](https://user-images.githubusercontent.com/689412/101372372-1d2dc000-38ac-11eb-9bb5-f0a498cbbfd9.png)

8. Upload the image file we referring to from the front matter "website.png"
Images need to be scaled to 240 width max or 180 height max. (Note: images 1000 px wide max seem to scale automatically and then display at an ok size on the post's page??)  

9. Additional images can be embedded in the text. Example: https://rism.info/rediscovered/2021/03/15/proofs-orlando-di-lasso-magnum-opus-musicum.html  

```{% include image file="/images/news/2021-03/proofs-orlando-di-lasso-magnum-opus-musicum1.jpg" %}```

10. At the bottom of the page, fill a comment that explain the step and, if necessary, provide a more elaborate description of the change. Select the "Commit directly to the [your-current-branch] branch" option and click "Commit changes"

![image](https://user-images.githubusercontent.com/689412/101372599-5cf4a780-38ac-11eb-8fa5-5b0b90fe0603.png)


## Special formatting
### Search for something
``https://github.com/rism-digital/rism.info/search?q=%22search+phrase%22&type=code``

### Contact email  
`[contact@rism.info](mailto:contact@rism.info)`

### Multiple images in news posts
#### Simple image with caption:
```
{% include image file="/images/news/2022-01/henle-blog-rahmer-2 erstausgabe-website.jpg" %}  
_Kistner first edition, 1838, mm. 118 to the end of the first movement._  
```
Examples:  
https://rism.info/new_publications/2020/12/07/joseph-bolognes-lamant-anonyme.html  has two images at top  
https://rism.info/library_collections/2021/07/29/operas-boughton-house-on-rism.html has images embedded throughout  

### Dimensions for embedded images:  
675 height is this one: https://rism.info/library_collections/2022/03/15/beethoven-at-the-british-library-online-resources.html#musical-sources-with-beethovens-annotations-and-corrections  

On this post https://rism.info/library_collections/2022/05/05/rism-at-the-university-of-illinois-at-urbana-champaign.html , the flow chart had dimensions of 1430 wide x 805 tall. It seemed to adjust automatically to the page.

### Embedding Google spreadsheets
This can be added to the embed link:  
`" width="700" height="1000"`  
For example:  
```  
<iframe src="https://docs.google.com/spreadsheets/d/e/2PACX-1vSJqw70UQolTO4WISo2Eqjh14BlGxtSyPf3mLBB5Jk6_leKwmRxxRMEeiQnMyFhmFK_SCS1SZsPC_AD/pubhtml?widget=true&headers=false" width="700" height="1000"></iframe> 
```  
as seen on https://rism.info/musical_anniversaries/2022/01/10/musician-anniversaries-2022.html

### Embedding YouTube videos or other media:
The "Embed" code can be used directly from the host webpage (this is known to work for YouTube videos and Facebook photo albums). The Embed code for YouTube is found by clicking on the "Share" button, then copying the "Embed" code. For example, for https://youtu.be/0RRhiywl1Mc?feature=shared:
```
<iframe width="560" height="315" src="https://www.youtube.com/embed/0RRhiywl1Mc?si=jXHNlAhAm0pgFXHc" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
```


### Forcing empty lines for spacing
Like if text is running into images. Enter this on a separate line to force a blank line.
`&nbsp;`

### Upcoming events
More colors here: https://bulma.io/documentation/elements/notification/  
```
<article class="notification is-warning is-light">
    <p class="has-text-weight-semibold">Upcoming events</p>
    <p>RISM will be at the 2023 IAML Congress in Cambridge, UK, 30 July–4 August. <a href="/publications/iaml-congresses/2023.html">Details here</a></p>
</article>
```