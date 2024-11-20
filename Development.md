### Setting up a development environment

1. Clone repo to the local environment in your IDE of choice. If you are new to Git/GitHub, check out [this article](https://www.digitalocean.com/community/tutorials/how-to-create-a-pull-request-on-github) for a broad overview.
   - Open the terminal & change the working directory to the location you want the repository cloned to.
   - `git clone https://github.com/codeforpdx/PASS.git` [learn more about git clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository?platform=linux) This will set the git origin to `https://github.com/codeforpdx/PASS.git`. By default, the branch is set to Master.
 [learn more about git remote](https://docs.github.com/en/get-started/getting-started-with-git/managing-remote-repositories)
   - Change the directory to the cloned directory, in this case, /PASS: `cd ./PASS`
   - Origin can be verified by running `git remote -v` which should show:

      ```
     origin https://github.com/codeforpdx/PASS.git (fetch)
     origin https://github.com/codeforpdx/PASS.git (push)
     ```

1. Create a new branch to work on your feature (We recommend doing this via terminal). Branches should all be based off of `Development`:
    
    A. `git switch Development` or `git checkout Development` - to switch to the Development branch.

    B. `git checkout -b "<your branch name>"` [learn more about git branches](https://www.atlassian.com/git/tutorials/using-branches/git-checkout) using the recommended naming convention:`<issue number><branch name>` with a concise title.
      > Example: `112/delete-client-modal`
  
  > This can also be done directly from an issue in GitHub with the following three steps(The default branch is Master and will need to be changed to Development). If done manually via the command line, link branch to corresponding GitHub issue.
  >
  > A. Create a branch by clicking `create a branch` under Development within the issues page.
  >
  >  <img src="https://drive.google.com/uc?id=11zUuOYSkv8K0CJE_snet12YSdyLDKP8q" width="200"/>

  > B. Select `change branch source`.
  >
  >  <img src="https://drive.google.com/uc?id=1ciU2NgtAjkEx3Pi5FnzxNxDjw0KkZXF-" width="200">

  > C. Select Development as the base branch.
  >
  >  <img src="https://drive.google.com/uc?id=1rqRkau7lxTVEcwRFc8NcHRf-Z4U_lVxb" width="200">

  - Work on feature in your own branch. Setup instructions to locally run PASS can be found in the [readme](../README.md).

  - When feature is ready:
    - run `git add .` to add all changed files in commit. or `git add <fileName>` to include an individual file.
    - run `git commit -m "some message about changes in commit"` with a concise message to describe what changes are included in the push.
    -  push to GitHub in terminal: `git push origin <your branch name>`

### Contribution guidelines

Contributions should be made via pull requests off the development branch. 

Here's an example of the full workflow:

1. Select a feature or issue to work on
2. Create a branch from the Development tree
3. Work on your branch
4. When the work is complete
   - Run linter and code formatted (ESlint and Prettier) to ensure compliance
   - Run unit tests VItest
5. Resolve any issues with linting, formatting, and testing
6. Start a pull request to merge your code with Development
   - Use the pull request template
   - Add relevant reviewers to your pull request
7. Make changes as requested by reviewers
8. Once approved, merge the branch
9. Once merged, close your branch


### Coding standards and style guides

   This project uses ESlint for linting and Prettier for code formatting. They are included as dependencies and will be installed while following the instructions of the readme. 
   - To lint your changes with ESLint follow the instructions 🚧NEEDS NEW INSTRUCTIONS
   - To format your changes with Prettier follow the instructions 🚧NEEDS NEW INSTRUCTIONS
   For VSCode users, there are extensions available on the VSCode marketplace for [ESlint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) and [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode).

### How to submit bug reports and feature requests

#### Bug Reporting

 - Bugs are reported via the GitHub built-in issues page for the repository https://github.com/codeforpdx/PASS/issues. 
  - Current bug reporting template can be found [here](../.github/ISSUE_TEMPLATE/bug_report.md) and will automatically populate when creating an issue in GitHub.

  Provide the information requested in the template.

#### Feature Requests

 - Features are requested via the GitHub built-in issue page for the repository https://github.com/codeforpdx/PASS/issues.
  - Current feature request template can be found [here](../.github/ISSUE_TEMPLATE/feature_request.md) and will automatically populate when creating an issue in GitHub.

#### Enhancement Requests

  - Enhancements are requested via the GitHub built-in issues page for the repository https://github.com/codeforpdx/PASS/issues. 
  - Current bug reporting template can be found [here](../.github/ISSUE_TEMPLATE/enhancement_request.md) and will automatically populate when creating an issue in GitHub.

### How to create a pull request

If you are new to GitHub and/or the team, feel free to make your first pull request on the README/Contributing documentation to familiarize yourself with the project and GitHub. Add any comments and/or feedback and request reviews.

-  Make a [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/requesting-a-pull-request-review) to the `Development` branch. Request reviews from team members - you’ll need their approval to merge. \*\*Make sure to close your branch once merged.

- Recommended reviewers to tag:
  - Development -- Jared K, Ka Hung L, Tim S, Scott B
  - Documentation -- Jared K, Ka Hung L
  - Include screenshots whenever you’re building a frontend feature.

### PASS Terminal Commands 💻

PASS uses JSdocs to document what functions within the app do.

To generate the full React development documentation of the application locally, the following command can be ran:

```shell
npm run docs
```
---

This will create the documentation within /docs via JSDoc. The documentation could easily be accessed locally by running:

```shell
npx serve docs
```
---

A local live server link to the documentation will be prepared at:

```shell
http://localhost:3000/
```
---

To clear the documentation from /docs, you can simply run the following command:

```shell
npm run docs:clear
```

This will clear all, but /docs/README.md from your branch.

---

- #### Linting

Linting and formatting for this project has also been setup using ESlint and Prettier. To lint your changes with ESLint, you can run:

```shell
npm run lint
```
---

To fix potential lint errors, you can run:

```shell
npm run lint:fix
```
---

You can also check the formatting of the existing code using Prettier by running:

```shell
npm run prettier:check
```
---

This will enable Prettier to check if the existing code follows the rules for this project in .prettierrc.js. To format the project with existing Prettier settings, simply run:

```shell
npm run prettier:run
```

- #### Run PASS Locally ⚙️

To get a running version of this branch, clone from this branch into a directory and run the following within the directory containing the package.json:

```shell
npm install
```
---

After installing the dependencies from package.json, run the following to start a local live server to view the application:

```shell
npm run dev
```
---

The local live server would be located in port 5173 and with the following URL:

```shell
http://localhost:5173/PASS/
```

From here you can access Solid servers online.

- #### Running with a local server ⚙️

PASS includes some dev tools that allow you to run a SOLID pod on your local machine for testing instead of an online provider.
To do so, you will need to edit the root `.env` file. If you don't have an existing .env in your project you can create one and copy over the pre-made example in `env.template` by running:

```
cp env.template .env
```

You can set the `VITE_SOLID_IDENTITY_PROVIDER` variable to `localhost:3000` (or where ever else you wish to host the server).

1. Start the SOLID server in a shell window

```shell
npm run podserver
```
  - You can change the port the server is listening on by using the `--port` or `-p` flags.

```shell
npm run podserver -- -p 1234
```
---

2. In another shell, start PASS

```shell
npm run dev
```

You should now have a PASS application running at `localhost:5173`, which logs into a server located at `localhost:3000`

3. Optionally, you can run `npm run start` which will run both `podserver` and `dev` commands concurrently and eliminates the need for two terminal windows.

- #### Customizing the local server

PASS is intended to work with any server that implements the SOLID protocol. However, to make development easier, we include Community Solid Server in our dev tools. The defaults work in most cases, but here are some common customizations:

You can change the port the server is listening on by using the `--port` or `-p` flags:

```shell
npm run podserver -- -p 1234
```
---

Note: The `npm run podserver` command will launch a server that stores documents on your local file system. If you don't want to store documents, and want all server data to be deleted on shutdown, you can run

 ```shell
 npm run podserver:temp
 ```

You can find more information on its configuration on the project's [github](https://github.com/CommunitySolidServer/CommunitySolidServer#configuring-the-server).

Latest version of this build allows for any Solid provider. However, it is recommended users to login through [https://solidcommunity.net](https://solidcommunity.net) or [https://opencommons.net](https://opencommons.net) if testing on a live Solid server, OR `localhost:3000` if testing in a local dev environment while it's still being worked on.

### Continuous integration and testing procedures

  - PASS uses[Vitest](https://vitest.dev/) for unit testing.
  - In Vitest, tests are simply async functions that throw errors for failures.
  - To run all repository unit tests `npm run test`
  - To run a single test `npm run test "<filename>.test.js"` 
    > Example: `npm run test "navBar.test.js"`

[Top of page ⬆️](#)