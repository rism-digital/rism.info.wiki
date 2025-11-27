A Link Checker tool trawls rism.info every Sunday. It will return a report of the dead links. 

To find the list, go to [Actions](https://github.com/rism-digital/rism.info/actions) and then scroll down to find the Link Checker workflow run. It will appear with a red X next to it:  

<img width="280" height="107" alt="image" src="https://github.com/user-attachments/assets/329fee6b-399e-4c40-9d84-f942c693a75b" />

Click on the workflow title "Link Checker" and it will take you to a list of the dead links. [Here is an example from November 23, 2025](https://github.com/rism-digital/rism.info/actions/runs/19611612274). 

## Strategies
1. The report groups the URLs by page. Keep in mind that some URLs might appear on multiple pages, so in some cases it is more efficient to fix all the URLs at once with find/replace rather than per page.
2. Give preference to links that look stable. Sometimes going to the next level up is a better choice, such as the general digital collections page rather than a music-specific page, or the organization's page rather than a subpage.
3. If the page is no longer live (this happens to pages for events a lot), search for the page on the [Internet Archive's Wayback Machine](https://web.archive.org/). If given a choice of archived versions, select the link closest in time to when the page was created. For blog posts, consider whether the original readers would have seen the post before or after the event. Generally, link to the archived version without comment.
4. If no archived version is available, remove the link and double-check that the text still makes sense as it is. Keep changes to the text to a minimum. Included a commented note at the bottom of the page that explains the situation (commented notes are not visible to readers). For example:
```
<!-- https://blah.com no longer online; no archived version available. -->
````
5. Websites can be archived on command, either through the [Save page now](https://web.archive.org/) service on the Internet Archive's website, or through Wayback Machine browser add-ons. 

## Excluding links from the check
Links can be muted so that they are ignored while the check runs. Add them to [the script here](https://github.com/rism-digital/rism.info/blob/staging/.github/workflows/link-checker.yml) under `exclude`. Make sure to periodically revisit the list in case there are changes or updates to the list of exclusions. Here are the current exclusions:
- `twitter.com`
- `opac.rism.info/search?id=` (and some others): These point to an ID but they are correct
- `www.bl.uk/manuscripts/` (and some others): Correcting links to BL digitized manuscripts will have to be a concerted effort once their website and collections are stable

Wait the following week to see what the effect was, and make further adjustments as necessary.

## Open questions
1. It is finding all our old URLs which are named in the page header, such as for `https://rism.info/musical_anniversaries/2020/11/05/the-reopening-of-the-vienna-state-opera-in-1955.html` it is flagging `http://www.rism.info/en/home/newsdetails/article/64/the-reopening-of-the-vienna-state-opera-in-1955.html`. The old URLs need to be ignored. 

