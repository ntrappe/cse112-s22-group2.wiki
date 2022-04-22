# CI/CD Roadmap

### Overview of the CI/CD Pipeline
![Image of stages of CI/CD](https://github.com/ntrappe/cse112-s22-group2/blob/main/admin/media/images/CI-CD-Pipeline.png)

## Linting
The linter runs on a **push** to all branches except the docs branch and **PRs**.
- HTML linter
- CSS linter
- Javascript linter

## Testing
The linter runs on a **push** to all branches except the docs branch and **PRs**.
### Types of Tests
- E2E
- UI
- Performance
- Accessibility

### Testing Tools
- Cypress
- Manual
- Lighthouse

## Docs
JS Docs are created on a **push** to the `main` branch (to cut down on commits).
- To be published on `gh-pages`

## Releases
- Draft a release
- Tag it with a version number like `v3.0.0`
- Select branch it will version
- Add release notes
- Publish

## Protections
Protections prohibit individuals from directly committing (need a review).
- Branches to protect: `gh-pages`, `main`, original?

## Dev Pipeline
- The developer should first make decide what they'll be working on and use **`Issues`** to break down the tasks, assign work, and add relevant labels. 
  - They should _**NEVER**_ code off of `main` but work off of a developer branch. 
- On **pushes** to all branches (except docs), the linter, code quality, and testing will run in **`Actions`**. 
- If successful, the developer can submit a **Pull Request (PR)**. 
  - They are required to tag a reviewer (or multiple), relevant **`Issue(s)`**, and add the specific tag: `PR: Needs Review`. 
- On **PRs**, the linter, code quality, and testing will run in **`Actions`**. 
- If successful, the assigned reviewer will manually go through the code and add comments. 
  - The reviewer is responsible for changing the tag to `PR: Reviewed with Comments`, `PR: Ready to Merge`, or `PR: Not Allowed`.
- If approved, the developer can **Merge** their code. 
- If this was **pushed** to `main`, JS Docs will be updated and we may create a **Release** (version).
- _**NOTHING**_ is triggered when adding to Wiki

