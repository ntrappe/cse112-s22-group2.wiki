# Onboarding

## Table of Contents
- [Developing Code](#developing-code)
- [Setup](#setup)
- [Testing](#testing)

## Developing Code

The `main` branch is configured to not allow direct modifications. When adding code, developers should create/use a **development branch** for their feature. This is to ensure that developers have the freedom to experiment with their code with no permanent repercussions to the `main` branch and so that the `main` branch remains functional at all times. Make sure that branches have informative names such as `dark-mode` rather than `dev2`. 

After completing an issue, developers should make a **Pull Request (PR)** to the main branch:
1. Navigate to your branch that you are making the PR for  
2. Click **`Pull Request`**
3. Fill in title and description for the PR
4. Add any necessary labels (e.g. sprint, `Issue` it addresses) and the reviewer.
5. Click **`Submit`**

***

## Helpful Git commands

### Setup: 

Clone the repository: 

      git clone https://github.com/ntrappe/cse112-s22-group2.git

Create a new branch: 

      git branch <my_name_branch>

Create and switch to a new branch:

      git checkout -b <my_name_branch>

### Branches: 

Switch to a branch: 

      git checkout <my_name_branch>

Confirming you switched branches 

      git branch -v

See if your branch is up-to-date

      git status

### Removing Changes on a Branch: 

Reset branch to most recent commit: 

      git reset --hard

Remove lingering files

      git clean -f -d

Remove a file after committing (not pushed yet):

      git reset --soft HEAD^1        # undo latest commit
      git rm --cached <file_name>    # delete file 
      git commit -m "message here"
 

### Updating Your Branch: 

Merge another branch into yours

      git pull origin <other_branch>

Pull in a file from another branch

      git checkout <other_branch> <path_to_file>

### Pushing: 

When you’ve created files or made changes: 

      git add .
      git commit -m "I updated ___"

Push to your branch:

      git push origin <my_name_branch>

### Pulling:

Get remote changes into your current branch:

      git pull

Get all current branches:

      git fetch

Check what branches you have:

      git branch -av

### Squashing commits:

      git rebase -i [HEAD or starting commit]~[number of commits from that point]
      // example: git rebase -i HEAD~6
      // "pick" the top commit then "squash" the others
      git push --force-with-lease

### Testing

Tests should either be in `testing/jest/` or `testing/cypress/`. Unit tests are more likely to be in `jest/` while
UI tests (especially if using ShadowDOM) should be in `cypress/`. Given tests in these folders:

#### To run Jest tests:

First install dependencies:

`npm i`

If this fails, run this instead:

`npm i --force`

Then run all the tests in `testing/jest/`:

`npm run jest_test`

#### To run Cypress tests:

First install dependencies:

`npm i`

If this fails, run this instead:

`npm i --force`

If you would like to print out the results of all tests in `testing/cypress/` in the terminal:

`npm run cypress_test`

If you want to see the tests in action using the Cypress UI:

Open `index.html` using `LiveServer`

`npm run cypress_start`
