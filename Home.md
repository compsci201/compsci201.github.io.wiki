Welcome to the compsci201.github.io wiki! This repo hosts Duke's CompSci 201 assignments on Github Pages.


# How to contribute

You'll need [Git](https://git-scm.com/) and [Jekyll](https://github.com/jekyll/jekyll). You may also find [Hub](https://github.com/jekyll/jekyll) useful (e.g. if you want to pull-request from command line).

After installing the above, clone the repo:

`git clone https://github.com/compsci201/compsci201.github.io.git`

`cd compsci201.github.io`

## Basic workflow

Make sure you're on the development branch:

`git checkout development`

Make sure you have the latest changes:

`git pull`

Make your new branch:

`git checkout -b your-branch-name`

---

Make your changes, then add them to staging:

`git add -A`

Commit your changes:

`git commit -m "Your commit message"`

Push your changes:

`git push`

---

When you're satisfied with your changes, rebase with development:

`git checkout development`

`git pull`

`git checkout your-branch-name`

`git rebase development`

And fix merge errors.

Once you're done rebasing, you can make a pull request on the Github website, or through command line:

`hub pull-request`

And assign someone to your pull request.

---

When your pull request gets approved, your changes will now be merged into development. To actually see the changes on the website, you need to merge the development branch with master:

`git checkout development`

`git pull`

`git checkout master`

`git merge development`