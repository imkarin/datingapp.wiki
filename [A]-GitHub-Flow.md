## Branches
Every individual feature will have it's own branch:
* `feature/matching`
* `feature/distancefilter`
* `feature/profile`

This way, every teammember can keep updating their own feature, without directly changing the master branch. Pull requests will be made after the team agrees that the code is ready to be merged.

Furthermore, there is a `fix` branch, in case any bugs occur in the master branch. We will try to fix errors in this branch, and then make a pull request when it's done.

## Commit often
Instead of keeping work local, and committing only large blobs of code, we strive to commit as often as possible. This way, we keep each other updated and troubleshooting becomes easier. It will also prevent merge conflicts from happening.

Everytime we update a segment of code, or complete a functionality, we commit the code to the branch we work on.

## Commit messages
We will stick to the seven golden rules of commit messages, found in [this article](https://chris.beams.io/posts/git-commit), as long as they apply to us:

1. [Separate subject from body with a blank line](https://chris.beams.io/posts/git-commit/#separate)
2. [Limit the subject line to 50 characters](https://chris.beams.io/posts/git-commit/#limit-50)
3. [Capitalize the subject line](https://chris.beams.io/posts/git-commit/#capitalize)
4. [Do not end the subject line with a period](https://chris.beams.io/posts/git-commit/#end)
5. [Use the imperative mood in the subject line](https://chris.beams.io/posts/git-commit/#imperative)
6. [Wrap the body at 72 characters](https://chris.beams.io/posts/git-commit/#wrap-72)
7. [Use the body to explain what and why vs. how](https://chris.beams.io/posts/git-commit/#why-not-how)

We'll also be categorizing our commits using [Gitmoji](https://gitmoji.carloscuesta.me/), to make our commit messages easier to find.

## Sources
de Vries, D. (2018, September 9). Using GitHub as a team. Retrieved from https://medium.com/@dandevri/using-github-as-a-team-61f189eaa8ff

How to Write a Git Commit Message. (n.d.). Retrieved March 20, 2020, from https://chris.beams.io/posts/git-commit/