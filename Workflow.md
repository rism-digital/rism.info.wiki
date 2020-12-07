## Workflow

The management of the website makes use of branches - see [here](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/about-branches) for an introduction on branches in Git and GitHub.

The default branch is `staging`, which is the branch were all the editing is gathered before their publications. The website for the `staging` branch is built every time a change is made to the content in that branch and published under `https://stage.rism.info`. Updating the website takes a couple of minutes and can be follow under the [Actions](https://github.com/rism-digital/rism.info/actions) of the repository. Since this is meant to be accessible only for review, the access to this website is password protected.

Once the content of the `staging` branch is ready to be published, the branch is *merged* into  the `master` branch, which holds to content of the website published under `https://www.rism.info`. The merge triggers the website to be updated.

### Editing and Pull Requests

Editing the content of the website is expected to happen in a separate branch, which will gather the different editing steps a user is making for the modification. Once this is complete, a pull request can be made for the branch can be *merged* into the `staging` branch:

![image](https://user-images.githubusercontent.com/689412/101354041-cc5e9d00-3894-11eb-9e56-b8fffbb4130f.png)

### Editing in GitHub vs Locally

For small modifications (e.g., correcting the content of a page, or adding a simple news), it is possible to perform the modifications directly from GitHub. This only require to have a user account and to be logged-in. See [here](https://docs.github.com/en/free-pro-team@latest/github/managing-files-in-a-repository/editing-files-in-your-repository) for a general introduction about it. 

It is helpful to make the distinction between a modification task (e.g. adding a news) vs the modifications steps. Typically, a task will consists of different steps (e.g., adding the news text in English, adding the image, adding the news text in German). In GitHub, each step will be one commit to your branch. Eventually, all the commits are grouped within one single pull request. 

For more complex modifications, it is recommended to clone the repository and to make the modifications locally before pushing them back to GitHub. With this setup, it is possible to group step together into one commit. File manipulation (copying, renaming, or moving files) is much easier.

### Switching Branches on GitHub 

When browsing the repository, you can select a branch to navigate and eventually to edit. By default, the `staging` branch is selected.

![image](https://user-images.githubusercontent.com/689412/101351489-f2823e00-3890-11eb-9c32-25f65be65a69.png)

If you already created a branch for your modifications for you modification task, you can switch to that branch there. Please make sure you are in the correct branch before making any further modification steps.

If you have not created a branch for your modification task (e.g., you are starting one), you will creat it when making the first modification step.
