Thank you for wanting to contribute to this project. The easiest way to start contributing would be to open up a pull request with the proposed additions/changes. We do have a few rules that we like to follow _(listed below)_ and would like potential contributors to follow as well.

## Table of Contents
- [Getting Started](#getting-started)
- [Best Practices](#best-practices)
- [Code Linting](#code-linitng)
- [Commits](#commits)

## Getting Started
We do have a slightly complicated setup and build process. The following steps guide you through the general process of setting up the system for dev purposes.

1. Fork the repository and create your branch from `development`. _(Depending on your needs you may want to create a branch from one of our other branches, but generally `development` is what has the most up-to-date features.)_
2. Clone the repository anywhere you prefer to keep your projects.
3. Run `npm install` to install all the dependencies required for the project.
4. Run `npm build` to create the `dist` directory. _(This is required for keeping up to date with `public` file changes)_
5. Create a symlink between the `dist` directory and the `a5e`(`data/systems/a5e`) directory.
6. Start up foundry on port `30000` and run `npm run dev`. This should get you a proxied server running on port `30001` where hot-reload changes can be observed.

With this, you'll have an environment that you can use to make changes or additions as you like.
