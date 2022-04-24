# CI/CD Workflow Files
#### Based on [CSE 110 - Group 33](https://github.com/ntrappe/cse110-w21-group33/)

### In **`Linting.yml`**
```ruby
name: Lint Code Base          # name of thing to run that will show up in Actions

on:                           # run on [action] across [branches]
  push:                       # action: push
    branches-ignore:          # branches: all BUT main
      - main

  workflow_dispatch:          # can be triggered manually on Actions

jobs:
  run-tests:
    name: Lint Code Base Job 
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v2

      # name what it will be linting/using
      - name: Run Eslint, Stylelint, Htmlhint
        run: | 
              npm i                 # handle installation on virtual machine
              npm run lint_test     # call the linting script from the package.json file
```

### In **`package.json`**
```ruby
{
    "scripts": {
        "lint-test": "eslint \"source/**/*.js\" \"testing/**/*.js\" && stylelint \"source/**/*.css\" && htmlhint \"source/**/*.html\"
        <add more scripts to run here>
    },
    "devDependencies": {
        "@babel/eslint-parser": "^7.13.10",
        "eslint": "^7.21.0",
        "eslint-config-airbnb": "^18.2.1",
        "eslint-config-prettier": "^8.1.0",
        "eslint-plugin-chai-friendly": "^0.6.0",
        "eslint-plugin-cypress": "^2.11.2",
        "eslint-plugin-import": "^2.22.1",
        "eslint-plugin-prettier": "^3.3.1",
        "prettier": "^2.2.1",
        "stylelint": "^13.12.0",
        "stylelint-config-standard": "^21.0.0"
    }
}
```

### In **`package-lock.json`**
```ruby
{
    "name": "cse112-s22-group2",
    "lockfileVersion": 1,
    "requires": true,
    "packages": {
        "": {
            "devDependencies": { <add dependencies like in previous file> },
            "node_modules/@babel": { <add dependencies> }
    }
}
```

### Running
#### In Github Actions:
```vi
Workflows
  Lint Code Base
```

#### Locally:
```vi
npm run lint_test
```
