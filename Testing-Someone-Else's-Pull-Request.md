This tutorial will show you how to checkout a pull request on your own computer. This can be very helpful when you want to find bugs and test out new features before they get merged into the main project.

1. Open the PR on [Github](https://github.com/TeamPorcupine/ProjectPorcupine/pulls). At the top of the PR page is a number which identifies it - `123` and the name of the author's branch -`branch-name`. Copy down both of these.

![Pull Request Header](http://i.imgur.com/vYccn2A.png)

2. Open git bash and ensure your working directory is clean by running `git status`

3. get a copy of the PR by typing `git fetch upstream pull/<id>/head:<branch>`. In this example you would type `git fetch upstream pull/123/head:branch-name`

4. Now that you have a copy of the branch, switch to it using `git checkout branch-name'. Your directory will now be an exact copy of the PR. Be sure to tell the author about any bugs or suggestions, as you cannot add your own changes to a pull request directly.

5. When you are done checking out their work, use `git checkout master` to return to your local version of Project Porcupine