# umi Documentation: How to Contribute

This wiki explains how to contribute to the umi documentation using GitHub as a collaborative framework. If you are not familiar with GitHub yet, take time to read this introduction to [GitHub](https://guides.github.com/introduction/flow/). If you are, then move to the next step!

## How the public website works

The mechanics of the documentation website is quite simple. First, the GitHub repository, where you are right now, hosts the "code" or the different parts making-up the _umi_ online documentation. Second, the actual public website is hosted elsewhere at [umidocs.readthedocs.io](http://umidocs.readthedocs.io). The folks at Readthedocs.org build the documentation and host it for us. This way, we are always sure there is a working version of the documentation available for users. Whenever this GitHub repository is updated (e.g. when someone contributes to a section), the `umidocs.readthedocs.io` website builds the newest version and updates the website within minutes. In other words, if you want to modify the public website, you must first change this repository. The following section will explain how to contribute to the repository.

![Workflow](assets/Getting-Started-c1ffb270.png)

## How to make your first contribution (commit)

The first step towards creating your first contribution is to look at the [issues](https://github.com/MITSustainableDesignLab/umidocs/issues) page. This page lists the current tasks, enhancements, and bugs for the project. They’re kind of like email—except they can be shared and discussed with the rest of your team. Most software projects have a bug tracker of some kind. GitHub’s tracker is called Issues, and has its own section in every repository.
![](assets/Getting-Started-76f95799.png)
Here, you can decide to start working on an issue. Maybe an issue was assigned to you? You can now work your magic and start contributing to the documentation.

To do so, the workflow works a little bit like this:
1. [Select or create an issue](#1-select-or-create-an-issue) you want to work on and then take note of the issue's name and number (e.g. issue\#2).
2. [Fork the project](#2-fork-the-project) to your own GitHub page (if it has not been already). **You only have to do this once**.
3. Head over to your personal repo and [create a branch](#3-create-branch) with the issue name. A branch name should always be explicit.
4. [Modify the code](#4-Modify-the-code).
5. Once you are satisfied with your code, [create a *pull request*](#5-create-a-pull-request) which will have the owners of the project review your code.
6. If your changes [pass the test](#6-wait-for-the-owners-to-accept-your-changes), your branch will be merged to the master branch, and updates to the public website will be reflected.

### 1. Select or create an issue
*section inspired by <https://guides.github.com/features/issues/>*

Here, just a little bit of info about issues. GitHub’s issue tracking is special because of its focus on collaboration, references, and excellent text formatting. A typical issue on GitHub looks a bit like this:
![](assets/Getting-Started-8663eb9a.png)
* A title and description describe what the issue is all about.
* Color-coded labels help you categorize and filter your issues (just like labels in email).
* A milestone acts like a container for issues. This is useful for associating issues with specific features or project phases (e.g. Weekly Sprint 9/5-9/16 or Shipping 1.0).
* One assignee is responsible for working on the issue at any given time.
* Comments allow anyone with access to the repository to provide feedback.

### 2. Fork the project
"Before the fork"
![](assets/Getting-Started-03d96c74.png)
"After the fork"
![](assets/Getting-Started-8ba8501d.png)
This will clone the project to your own repository and allow you to modify the code/documentation without affecting the original (master) branch. Creating a “fork” is producing a personal copy of someone else’s project. Forks act as a sort of bridge between the original repository and your personal copy.

To test the workflow, it is recommended to work with *Github for Desktop* or any other git-enabled handler such as [GitKraken](https://www.gitkraken.com) (free for students). To download the desktop application, head over to <https://desktop.github.com> (free for everyone).

#### Clone your fork
You’ve successfully forked the umidocs repository, but so far, it only exists on GitHub. To be able to work on the project, you will need to clone it to your computer.

If you’re using GitHub for Desktop application, this process is a breeze. On your fork of umidocs, navigate over to the bottom of the right hand side bar and click Clone in Desktop. Once we click this, it’ll ask us if we want to launch our desktop application to clone the repository, and where we want to save it. Pick a location on your computer that you feel comfortable with creating files and folders.

### 3. Create branch
*section inspired by <https://guides.github.com/introduction/flow/>*

When you're working on a project, you're going to have a bunch of different features or ideas in progress at any given time – some of which are ready to go, and others which are not. Branching exists to help you manage this workflow.

When you create a branch in your project, you're creating an environment where you can try out new ideas. Changes you make on a branch don't affect the master branch, so you're free to experiment and commit changes, safe in the knowledge that your branch won't be merged until it's ready to be reviewed by someone you're collaborating with.

Before making any changes to the files, create a branch and give it the issue name and number as well as any other information you feel is necessary to easily identify the branch.

### 4. Modify the code
Go ahead and make a few changes to the project using your favorite text editor, like [Atom](https://atom.io).

For this online documentation, we are using the power of Markdown to help us create beautiful documents without having extensive coding capabilities. Head over to [Mastering Markdown](https://guides.github.com/features/mastering-markdown/) to learn a little bit about this styling framework and make sure to download and keep this [cheatsheet](https://guides.github.com/pdfs/markdown-cheatsheet-online.pdf) within reach:
[![](assets/Getting-Started-c9a210d6.png)](https://guides.github.com/pdfs/markdown-cheatsheet-online.pdf)

> For more detail on how to write specific sections of the documentation, head over to the [Contribution Guidelines](#).

When you’re ready to submit your changes, type up a commit summary in GitHub for Desktop, and click Commit. If you are working from the online editor, the process is very similar.
![](assets/Getting-Started-395fe484.png)
This step will commit the changes to your personal master branch but not affect yet the main project. Do submit your changes, [create a *pull request*](#5-create-a-pull-request).

### 5. Create a pull request
At last, you’re ready to propose changes into the main project! This is the final step in producing a fork of someone else’s project, and arguably the most important.

To do so, head on over to the repository on GitHub.com where your project lives. For this project, it would be at `https://www.github.com/<your_username>/umidocs`. You’ll see a banner indicating that you’ve recently pushed a new branch, and that you can submit this branch “upstream,” to the original repository:![](assets/Getting-Started-50b08271.png)
Clicking on Compare and Pull Request sends you to a discussion page, where you can enter a title and optional description. It’s important to provide as much useful information and a rationale for why you’re making this Pull Request in the first place. The project owner needs to be able to determine whether your change is as useful to everyone as you think it is.

When you’re ready typing out your heartfelt argument, click on Send pull request. You’re done!
![](assets/Getting-Started-ff77cefd.png)
### 6. Wait for the owners to accept your changes
For many projects, don’t be offended if the project owner rejects your Pull Request, or asks for more information on why it’s been made. It may even be that the project owner chooses not to merge your pull request, and that’s totally okay. Your copy will exist in infamy on the Internet. And who knows–maybe someone you’ve never met will find your changes much more valuable than the original project. Share and share alike!
