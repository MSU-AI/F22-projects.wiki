- [Git and GitHub](#git-and-github)
- [Basics](#basics)
  * [Create your first GitHub repository](#create-your-first-github-repository)
  * [Installing git locally](#installing-git-locally)
  * [Downloading GitHub repo (git clone)](#downloading-github-repo--git-clone-)
  * [Open the local clone with VS Code](#open-the-local-clone-with-vs-code)
  * [Edit README](#edit-readme)
  * [Commit changes](#commit-changes)
  * [Git push](#git-push)
- [Advanced](#advanced)
  * [Branch](#branch)
  * [Pull request](#pull-request)
  * [Fork](#fork)
  * [Issues](#issues)
- [References](#references)

---

Have you ever found yourself naming files into something like `homework1.txt`, `homework1-final.txt`, `homework1-final2.txt`, etc.? To make things worse, can you imagine collaborating with multiple developers with all these mess? You should try version control with GitHub!

---

<details open><summary>

# Git and GitHub

</summary>

Git and GitHub are not exactly the same thing. Git is a version control system which you can use with or without the internet, whereas GitHub (GitLab, Bigbucket, etc.) is a kind of hosting service built on top of Git and allows developers to collaborate more easily online. In our club, we will be using GitHub extensively for the projects.

If you are familiar with command-line interface (CLI), you can start by learning the `git` command. Otherwise, it is usually better to start with GitHub and use some IDE that supports Git / GitHub, e.g. VS Code. This wiki article will mostly be focusing on the later approach.

</details>


---

<details open><summary>

# Basics

</summary>

<details open><summary>

## Create your first GitHub repository

</summary>

First, go to https://github.com/, and make sure you have signed in. If you do not have an account yet, visit https://github.com/signup. You can link more than one emails to your GitHub account. If one of the emails is an MSU email, it is possible for you to get the [GitHub Student Developer Pack](https://education.github.com/pack), which gives you access to GitHub Pro until your graduation.

Once you have a GitHub account, click the "plus" icon at the top-right corner and select "New repository". Or you can just visit https://github.com/new.

<img width="600" alt="image" src="https://user-images.githubusercontent.com/21100851/193485324-a0fbdd5b-0326-47f1-a6a9-f7fc51278fb8.png">

- Repository name: Give your repo a cool name. You can always rename it later, but then your repo's URL will be changed too.
- Description: This is where you put down what your project is trying to achieve. This should not be too long. You can write longer description in README later.
- Public / Private: For all club projects, you should select "Public".
- README: You are highly encouraged to provide a README for every repo. Here are some tips on how to write a good README: https://www.freecodecamp.org/news/how-to-write-a-good-readme-file/
- `.gitignore`: This is the file where you specify files or folders that do not want to be tracked by git. If you do not understand what it does, simply select a template according to the primary language of your project.
- License: Always select a license for your repo, even if you don't care about people "stealing" your ideas. If you truly do not care, just go with "MIT License". Nonetheless, it is important to realize that everything put on GitHub is considered open-source, regardless of the license you choose. The license will not stop anyone from using your code (legally). It's just there to specify how you allow your code to be used, e.g. "GNU General Public License" (GPL) requires people who use your code to use the same license and make their code open-source too. Here is a nice GitHub Gist explaining all the licenses in simple English: https://gist.github.com/nicolasdao/a7adda51f2f185e8d2700e1573d8a633

Once you have created the repo, go to your profile and select the "Repositories" tab. You should now see the new repo there.

<img width="400" alt="image" src="https://user-images.githubusercontent.com/21100851/193486263-a871a9f8-9513-401e-a506-0b03039740c8.png">

</details>

<details open><summary>

## Installing git locally

</summary>

To start working on the repo we just created, we may want to download the repo to our local computer. There are many ways to do this, but we are going to use `git`. For Linux and Mac OS users, simply open your terminal and try typing
```console
git --version
```

Most likely, `git` is already pre-installed. Otherwise, you can install it as following:
- Windows: https://git-scm.com/download/win (most people should select the Standalone Installer for "64-bit Git for Windows Setup").
- Mac OS: https://git-scm.com/download/mac
- Linux: https://git-scm.com/download/linux

</details>

<details open><summary>

## Downloading GitHub repo (git clone)

</summary>

To download or to git clone a GitHub repo, open the repo on GitHub, and click on the green button "Code". Copy the web URL under the HTTPS tab. You can just click the <img width="30" alt="image" src="https://user-images.githubusercontent.com/21100851/193488194-66a6b5b3-b647-4782-8276-516fa248e964.png"> icon to copy the whole URL. Notice that this URL is slightly different from the one on your browser's address bar - the URL for git clone has a suffix of `.git` attached to the end.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/21100851/193487614-fa8859e2-0447-4863-8800-b1b0d4ce39fa.png">

Next, open up a terminal and navigate to a directory where you want to download the GitHub repo. The GitHub repo will be downloaded as a directory, so you do not have to create another directory for it. Now do
```console
git clone https://github.com/MSU-AI/my-first-repository.git
```
And you should see a directory named `my-first-repository` has been created.

## Open the local clone with VS Code

If you are using VS Code, you should be able to open the directory by invoking the `code` command:
```console
code my-first-repository
```

This opens up VS Code with `my-first-repository` as the selected folder. This allows VS Code to identify the "git structure" of your repo, minimizing the need for command-line interface (CLI).

<img width="400" alt="image" src="https://user-images.githubusercontent.com/21100851/193488905-be2d6ebd-e2c1-4e32-9aea-032a6e83fa35.png">
<img width="374" alt="image" src="https://user-images.githubusercontent.com/21100851/193490640-f1816c5c-9169-42cb-8d7a-fbed86377aca.png">

</details>

<details open><summary>

## Edit README

</summary>

The default README generated by GitHub when we first created the repo is kind of ugly:

<img width="400" alt="image" src="https://user-images.githubusercontent.com/21100851/193491022-49b94f35-94a9-4770-8118-02902e9b1d41.png">

Let's change it into something nicer, and use this as an opportunity to learn about `git commit`.

On VS Code, open the file `README.md`. The file extension `.md` means the document is written in [Markdown](https://www.markdownguide.org/). GitHub supports Markdown rendering, so any `.md` files will be rendered for display instead of displaying the raw text content.

To create a title with Markdown, we use the character `#` followed by a space. To see how `README.md` will get rendered inside VS Code, you can install the extension [Markdown Preview Github Styling](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-preview-github-styles).

<img width="600" alt="image" src="https://user-images.githubusercontent.com/21100851/193491832-fa32b4ee-5497-4afc-818f-9d1df7da1711.png">
<img width="550" alt="image" src="https://user-images.githubusercontent.com/21100851/193491006-5f4c6ff7-3d77-4c33-a3c8-4fb4e73a167d.png">

It is awkward to see our title hyphenated. We did that because a GitHub repo's name must not be separated by any space. But in a documentation like README, we should just write regular English:

<img width="338" alt="image" src="https://user-images.githubusercontent.com/21100851/193493502-20167947-4d7c-42f8-8612-5bd8188a76f4.png">

Two things to take note:
1. In `README.md`, you can see a blue vertical line between the line numbers and the text content <img width="60" alt="image" src="https://user-images.githubusercontent.com/21100851/193493034-4ce2dd38-166d-471f-9ed8-8cdb4efc2fb9.png">. This is called a [gutter indicator](https://code.visualstudio.com/docs/sourcecontrol/overview#_gutter-indicators), indicating the content from these lines have been modified.
2. On the left panel, we see a blue circle "notification" at the source control icon <img width="30" alt="image" src="https://user-images.githubusercontent.com/21100851/193492963-6b5408b6-f4aa-4f42-a2cf-1939f7732da8.png">, indicating that one change has been observed in current git repository.

One nice thing about Git is the ability to quickly inspect all changes that have been made. Click on the "Source Control" icon, and then the `README.md`. VS Code will open up a "Working Tree" view for the file:

<img width="900" alt="image" src="https://user-images.githubusercontent.com/21100851/193493540-ef52feac-a3f9-402a-8757-dbce4fe8acdb.png">

</details>

<details open><summary>

## Commit changes

</summary>

A commit is pretty much like saving a file, but it is usually done much less frequently. On a Git repository, a `git commit` will permanently save the state of the repo. So any time in the future, it is always possible to revert your project back into any committed state. Of course, Git does not actually save many copies of the whole project. Instead, it saves only the changes in each commit, and uses some intelligent algorithm to manage all those git commits.

To commit a change, there are three steps.

We have already done the first step: make some modification. Any files that have been modified since previous `git commit` will automatically be identified as "_Changes not staged for commit_" (try `git status` on terminal). What does it mean by "not staged"? That brings us to the second step: staging changes. To better explain what it does, let us make another modification in our repo, in the `LICENSE` file:

<img width="900" alt="image" src="https://user-images.githubusercontent.com/21100851/193495482-19d3b3e5-619d-4eac-832b-c9f6e0bb5c32.png">

So now we have two changes that are not staged. To stage a change, we simply click on the plus icon <img width="18" alt="image" src="https://user-images.githubusercontent.com/21100851/193495580-5afae5d4-2c92-41e6-826f-467e1c676200.png">:

<img width="236" alt="image" src="https://user-images.githubusercontent.com/21100851/193495683-b48191ce-eecc-4026-9319-1a469f397e70.png">

We have staged `LICENSE`. Finally the third step: commit. To make a `git commit`, you must provide a commit message. A commit message should be succinct yet descriptive in telling the future developers what were the changes. Once you are done, just click the "Commit" button.

<img width="236" alt="image" src="https://user-images.githubusercontent.com/21100851/193495858-d1e0c201-38cc-4312-9cf7-cb26a375028c.png">

It is now time to explain why there is a staging step before commit. When working on a project, you will often find yourself having made changes to multiple files. Some changes might be ready to share with other collaborators (so you need a commit), whereas some might not be done yet. This extra staging step allows users to commit only part of the changes. In fact, even within one single file, you can choose to stage just some of lines, but not the rest.

<img width="956" alt="image" src="https://user-images.githubusercontent.com/21100851/193496522-46016766-5894-448b-9e73-c6f56b528b22.png">

</details>

<details open><summary>

## Git push

</summary>

After you have made a commit, the commit is only available in your own local computer. To share it back with other collaborators on GitHub, you need to `git push` your commit(s) to "remote" (GitHub). On VS Code, this can be done by clicking the synchronization icon <img width="50" alt="image" src="https://user-images.githubusercontent.com/21100851/193496894-e70111c5-07e3-4fcf-98f2-e31708c21390.png">:

<img width="314" alt="image" src="https://user-images.githubusercontent.com/21100851/193496636-a90104a3-b7f8-4a19-9d15-4bcb7b30baa0.png">

Now that you have pushed your commit, if you visit the GitHub repo, you will see the change has been applied:

<img width="384" alt="image" src="https://user-images.githubusercontent.com/21100851/193497746-ac24ef37-97f4-4f35-923e-3d0531fa645b.png">

Conversely, if there are changes made in the remote source (GitHub) but not in your local copy, you would need to do a `git pull` to pull those commits from GitHub to your local computer.

<img width="452" alt="image" src="https://user-images.githubusercontent.com/21100851/193497033-8f1137ae-29a5-489f-a39b-a72f36aa2ff0.png">

Git pull is pretty much like "download". Notice that we do not have to `git clone` again. Nor do we have to copy the URL or open up browser in anyway to "download" any files. This is where using Git can be convenient for synchronizing the entire codebase between local and remote. Imagine the other way of doing things, say, you had chosen to download the repo as a ZIP file, then synchronizing changes would have been tedious.

<img width="500" alt="image" src="https://user-images.githubusercontent.com/21100851/193487614-fa8859e2-0447-4863-8800-b1b0d4ce39fa.png">

</details>

</details>


<details open><summary>

# Advanced

</summary>

<details open><summary>

## Branch

</summary>

Branches come in handy when collaborating with multiple developers. Below is a schematic drawing of what branches are for:

[![image](https://user-images.githubusercontent.com/21100851/193498954-e65e6d99-0b41-4b74-99a3-96d4dc33d400.png)](https://betterprogramming.pub/git-branching-strategy-for-better-team-collaboration-aacb5f235d05)

When a repo is first created, there is only one branch called the `main` branch (used to be called the `master` branch). Things will turn messy real quick if everyone starts making their own changes and commits directly to this one branch. To solve this issue, Git allows the creation of branches, where each branch have ideally one person working on it for one single feature. A `develop` branch is also very common if the project has deployment step (e.g. publishing an app). In that case, feature branches will only be merged into the `develop` branch. The `main` branch only gets updated when a new version of the app is released.

To create a new branch on VS Code, we click at the following icon:

<img width="350" alt="image" src="https://user-images.githubusercontent.com/21100851/193499844-2c64b5b9-ce29-40be-8a06-92be9119350b.png">
<img width="600" alt="image" src="https://user-images.githubusercontent.com/21100851/193499905-4544f4f5-f162-4c60-8518-8deb50ca08fe.png">

For now, we can just select "+ Create new branch...", but you can imagine scenarios when "+ Create new branch from..." to be useful, too. We should give the new branch a name:

<img width="500" alt="image" src="https://user-images.githubusercontent.com/21100851/193500429-007f45fa-6e04-445e-a926-a4ce8934d8c1.png">

Here, the new branch is named `feat/fancy-readme` to indicate we are about to add a feature (`feat`) of fancy README content. Every project has its own naming guidelines. Here is a reference: https://learn.microsoft.com/en-us/azure/devops/repos/git/git-branching-guidance?view=azure-devops#name-your-feature-branches-by-convention

Once the new branch is created, you will notice a button that allows you to "Publish" your branch. This means to "push" the `feat/fancy-readme` to GitHub. Not all branches need to be pushed to GitHub. Sometimes you could be just making your own little experimentation, then it is fine to keep their branch local only. Publishing a local branch to remote is useful when you want other developers to review your work (on the branch), or you are trying to make a "pull request".

<img width="500" alt="image" src="https://user-images.githubusercontent.com/21100851/193500895-05d0a49e-ee36-4474-af63-541094bace50.png">

</details>


<details open><summary>

## Pull request

</summary>

There are many ways for branch merging to happen. Most of the time, we merge two branches by opening a pull request (PR). To see how this can be done, we first make some changes on the `README.md` and commit. Make sure you are already on the feature branch, `feat/fancy-readme`.

<img width="919" alt="image" src="https://user-images.githubusercontent.com/21100851/193501598-8cfadbb8-70f7-4f79-ad34-79e50d4ec946.png">

Now we would like have this fancies README content to be merged back into the `main` branch. Since the `main` branch is public and crucial, it is better to have the merging happens on GitHub remotely, rather than just locally. This way, all developers can be aware of the merging immediately.

Click the "publish branch" icon <img width="16" alt="image" src="https://user-images.githubusercontent.com/21100851/193502106-4bf0d5e0-2a1e-49d5-8cb0-b4ee3f4110f1.png">. Now open your browser and go to the GitHub repo, you should see a notice like below:

<img width="900" alt="image" src="https://user-images.githubusercontent.com/21100851/193502170-e909430a-e67e-4973-84f9-600bc3a6e8f3.png">

Click "Compare & pull request", and that should bring you to a page that opens a PR:

<img width="571" alt="image" src="https://user-images.githubusercontent.com/21100851/193502396-bcc4900c-e9b7-410f-b948-dc0a27062abe.png">

Fill in the PR form accordingly. The title for this PR is the same as our commit message because there was only one commit. If there have been more than one commits, please use give a title that can summarize the feature you are implementing.

<img width="900" alt="image" src="https://user-images.githubusercontent.com/21100851/193502508-a88a914f-99ff-41f4-87b8-d2aff6cfaa5e.png">

Once a pull request has been created, GitHub will tell you know merging is possible. There are many scenarios that could happen from this point onward, we will mention one scenario, which is the case where you are not the owner, and merging is blocked until your PR has been reviewed.

<img width="700" alt="image" src="https://user-images.githubusercontent.com/21100851/193502994-d975a56e-70fe-418c-bf13-8e03911a38ff.png">

In this example, there is a checkbox saying "_Merge without waiting for requirements to be met (bypass branch protections)_". This is because the author of this PR (me, the writer) is the owner of the repo. You may or may not see this option available to you. Either way, a good practice is to always wait for reviews even if you have direct access, unless you are the only one working on that repo.

If your contribution is good, your PR will be approved and merged. You can then choose to delete the branch or keep it. Usually it is good to keep the branch for some time in case you still somehow need it in the future.

<img width="600" alt="image" src="https://user-images.githubusercontent.com/21100851/193503501-61bc1162-abe1-4824-adce-72391ec70ee8.png">

If we now go back to the GitHub repo's page, we will notice that our fancy "to-learn" list has been updated to the `main` branch!

<img width="500" alt="image" src="https://user-images.githubusercontent.com/21100851/193503682-dd1dd0da-723d-462b-9a16-37a3c9ee19b1.png">

</details>

<details open><summary>

## Fork

</summary>

Actually a more common scenario when participating in an open-source project where you don't even have the privilege to create a branch is "forking". To fork a repository, simply click on the icon <img width="90" alt="image" src="https://user-images.githubusercontent.com/21100851/193504161-e98789f0-0aa9-4ec7-b659-de9f80f63283.png"> located at the top-right corner:

<img width="600" alt="image" src="https://user-images.githubusercontent.com/21100851/193504151-70f60d2b-c873-4550-8784-03393eb68704.png">

What fork does is to create a new repository under your name (instead of MSU AI Club) with identical content to the original repo. By default, only the `main` branch is being forked (copied).

Now, you can now edit the same code but on your own forked version of the repo. Follow the good practice of making a branch for every feature or hotfix, and make a pull request back to the original repo when you are done.

</details>

<details open><summary>

## Issues

</summary>

"Issues" is a place for users or developers to report bugs, request issues, or even ask questions (if the repo does not offer a "Discussions" section).

<img width="900" alt="image" src="https://user-images.githubusercontent.com/21100851/193504986-b5f77d35-861b-420f-a45d-fb9749fa93af.png">

It is very straightforward to open an issue. Some projects might have their own template and guidelines for creating an issue. Please try your best to follow their conventions.

<img width="900" alt="image" src="https://user-images.githubusercontent.com/21100851/193505248-a0adaf8f-0f45-4680-a1c9-42474bf8df62.png">

As a developer, one nice thing about GitHub issue is that you can easily [link a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue), making it easy to track things down (see https://github.com/features/issues).

[<img width="900" alt="image" src="https://user-images.githubusercontent.com/21100851/193505997-3fe43834-74f5-4ef3-9a99-e9df257abf20.png">](https://github.com/features/issues)

In fact, some developers even adhere to some principle called [issue-driven development](https://gist.github.com/simaki/8411a09e6aec61176acb7a319bb2932f).

</details>

</details>



<details open><summary>

# References

</summary>

- Getting started with GitHub: https://docs.github.com/en/get-started
- How to use GitHub on Visual Studio Code: https://code.visualstudio.com/docs/sourcecontrol/overview

</details>