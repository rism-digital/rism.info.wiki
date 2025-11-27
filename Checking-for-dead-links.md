A Link Checker tool trawls rism.info every Sunday. It will return a report of the dead links. 

To find the list, go to [Actions](https://github.com/rism-digital/rism.info/actions) and then scroll down to find the Link Checker workflow run. It will appear with a red X next to it:  

<img width="280" height="107" alt="image" src="https://github.com/user-attachments/assets/329fee6b-399e-4c40-9d84-f942c693a75b" />

Click on the workflow title "Link Checker" and it will take you to a list of the dead links. ([Here is an example from November 23, 2025](https://github.com/rism-digital/rism.info/actions/runs/19611612274)). 

## Strategies
1. Give preference to links that look stable. Sometimes going to the next level up is a better choice, such as the general digital collections page rather than a music-specific page, or the organization's page rather than a subpage.
2. If the page is no longer live (this happens to pages for events a lot), search for the page on the [Internet Archive's Wayback Machine](https://web.archive.org/). If given a choice of archived versions, select the link closest in time to when the page was created. For blog posts, consider whether the original readers would have seen the post before or after the conference. Generally, link to the archived version without comment.
3. If no archived version is available, remove the link and double-check that the text still makes sense as it is. Keep changes to the text to a minimum. Included a commented note at the bottom of the page that explains what you did. For example:
```
<!-- https://blah.com no longer online; no archived version available. -->
````

## Excluding links from the check
Links can be muted so that they are ignored from the check. Add them to [the script here](https://github.com/rism-digital/rism.info/blob/staging/.github/workflows/link-checker.yml#L32) under `EXCLUDED_KEYWORDS:`. Make sure to periodically revisit the list in case there are changes or updates to the list of exclusions. Here are the current exclusions:
- `twitter.com`
- `opac.rism.info/search?id=`: These point to an ID but they are correct
- `www.bl.uk/manuscripts/`: Correcting links to BL digitized manuscripts will have to be a concerted effort once their website and collections are stable

Wait the following week to see what the effect was, and make further adjustments as necessary.
