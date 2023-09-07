First, update your _git configuration_ using `bash build/git-init.sh`

# Common
1. **Use the commit [semantic](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716)** for your commit messages.
    * Example: `feat: add user controller`, `fix: debug print console`
2. **Pull before Push**: Always pull the branch before pushing. Get your local version updated and test your work _again_ before pushing.
3. **Don’t overpush**: don’t push at every commit, you will launch the pipeline everytime you push one commit on GitHub.
    * **Push only** after a few commits etc..
4. **Create feature branches**: We do not work globally on `develop` branch, to avoid as many conflicts as possible: we are working on _feature branches_: Every time we need to add something to the project. We work on a separate branch, and **create a merge request**.
    * The branch must respect this format: `feature/<up to three words>`
    * Example `feature/add-user-controller`
5. **Create bugfix branches**: Same as **4.**
    * The branch must respect this format: `bugfix/<up to three words>`
    * Example `bugfix/auth-login-page`
    
# Merge Requests and code reviews
_When your `feature/` or `bugfix/` branch is ready to be merged to `develop` follow theses steps:_
1. Check the linting and the tests on your workstation.
2. Push your changes
3. Create a Merge Request **from** `your-branch` **to** `develop`.
4. Add a description.
5. Your branch must be squashed and deleted after the merge.
6. You must **rebase** `develop` on your branch and resolve conflicts if there are any.
7. Ask for **someone else** to review your code
    * Check the code
    * Test the code
    * Check the output
    * Take note
8. If you need to make changes, do it in this branch, do not create another branch.
