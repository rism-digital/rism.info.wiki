## Modify the Text of a Page

1. Locate the file in the GitHub repository

2. Open the file for editing by clicking on the pencil button

![image](https://user-images.githubusercontent.com/689412/101367407-69760180-38a6-11eb-8176-a712269c85e6.png)

3. Modify the text

4. At the bottom of the page, fill a comment that explain the step and, if necessary, provide a more elaborate description of the change. Select the "Create a new branch for the commit" option and give an appropriate branch name.

![image](https://user-images.githubusercontent.com/689412/101368082-05a00880-38a7-11eb-9cda-f6ae69452fa2.png)

5. Click "Propose changes"

6. Open a pull request that will submit the changes to the *staging* branch by clicking "Create pull request"

![image](https://user-images.githubusercontent.com/689412/101368573-9840a780-38a7-11eb-8ace-a43781c57324.png)

## Adding a News

1. In the repository, go to the current month directory in `_posts/en/` and click the "Add file / Create new file" button

![image](https://user-images.githubusercontent.com/689412/101370024-413bd200-38a9-11eb-9db1-0e7d25a6a9be.png)

2. Enter the file of the news file, all lower case and with no spaces and no quotes, and with a .md extension

*Remark : if the month directory does not exist yet, simply go one level up to `_posts/en` and give `2020-12/news-file-name.md` as new file name*

3. Add the front matter following this example:
```markdown
---
layout: post
title: "Launch of the new RISM Website"
date: 2020-12-08
lang: en
post: true
category: new_at_rism
image: "/images/news/2020-12/website.png"
email: laurent.pugin@rism-ch.org
author: 'Laurent Pugin'
---
```
*Remark: make sure there are no conflicting quotes in the title and the the category is the one you want to choose!



