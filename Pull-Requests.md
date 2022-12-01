1. Create a fork of the [bigER repository](https://github.com/borkdominik/bigER) on GitHub
2. Clone the forked repository locally:
```bash
git clone https://github.com/USERNAME/bigER.gi
```
3. Track the upstream (original) repository as remote:
```bash
git remote add upstream https://github.com/borkdominik/bigER.git
```
4.  Create a new branch and commit your changes:
```bash
# base changes from master
git checkout master

# create a new branch
git checkout -b new-feature

# commit changes
git commit -m "Description of Change"
```
5. If changes have been pushed to the remote repository, the branch in the local fork should be cleaned up before submitting a pull request.
```bash
# Merge changes from upstream
git fetch upstream
git checkout master
git merge upstream/master

# Rebase feature branch onto updated master
git checkout newfeature
git rebase master

# optionally, squash commits through interactive rebase
git checkout
git rebase -i master
```
6. Push the changes to GitHub
```bash
git push origin new-feature
```
7. Submit a new Pull Request on GitHub from the feature branch of the fork to the main branch of the remote repository.

---

For more information, see the following pages:
- [GitHub Docs - Contributing to projects](https://docs.github.com/en/get-started/quickstart/contributing-to-projects)
- [GitHub Docs - Working with forks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks)