Here are the steps to set up the development environment:
- Always use the `dev` branch for development.
- Run `npm install` from the root directory of your repository.
- Important files:
  - `tools/config.json`: It lists all the required files for build.
- Important scripts:
  - `npm starts`: Starts a local webserver for development.
  - `npm run test`: Runs all of the tests.
  - `npm run update`: Updates all of the file includes based on the config file.
  - `npm run build`: Builds the releasable version of the website.