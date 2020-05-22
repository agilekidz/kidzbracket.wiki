# Overview

## Server - client architecture
We're using Apollo Server in our backend and Apollo Client in our frontend.


## GraphQL for communication protocol
We use GraphQL for data query and manipulation and we use TypeGraphQL for building GraphQL API's in TypeScript. 

## Developer tools
### TypeScript - less painful JavaScript
TypeScript is a layer on top of JavaScript that adds type annotations and everything that comes with that, such as type checking to make sure that the right types are send to functions, that a function or property exists on an object etc. Simply helps avoid all kinds of bugs related to types.

#### Documentation
The documentation for TypeScript can be found [here](https://www.typescriptlang.org/docs/home.html).

### Yarn - JavaScript package management
Yarn is a JavaScript dependency manager, which allows for easily adding and removing dependencies (such as React and Express). Yarn also has a feature called yarn workspaces, which makes it easy to manage dependencies in a monorepo (a monorepo is a repository containing multiple applications/packages, e.g. packages/frontend and packages/backend). Running the install command anywhere within the project installs all the dependencies for all the packages in the project.

#### Documentation
The documentation for Yarn can found [here](https://classic.yarnpkg.com/en/docs/).

### Docker - consistent environment
Docker is a tool to easily run applications, using containers.

#### Documentation
The documentation for Docker can be found [here](https://www.docker.com/get-started).

### ESLint - JavaScript linting
ESLint is a very configurable linting tool for JavaScript. Helps maintain high code quality in an easy way.

#### Documentation
The documentation for ESLint can be found [here](https://eslint.org/docs/user-guide/getting-started).

### Rules

### Prettier - Formatting code (JavaScript etc.)
Prettier is an opinionated code formatter that integrates well with ESLint.

#### Documentation
The documentation for Prettier can be found [here](https://prettier.io/docs/en/install.html).

### Rules

### Hooks
#### Which ones

### TravisCI - continuous integration
TravisCI is an continuous integration platform that works well with GitHub. When code is pushed to the GitHub repository Travis automatically builds, lints, and tests the project to make sure everything is working as intended. If Travis finds build, lint, or test errors it reports back to GitHub, preventing merging code that does not work properly.

#### Documentation
The documentation for TravisCI can be found [here](https://docs.travis-ci.com/user/tutorial/).
