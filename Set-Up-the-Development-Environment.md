Here are the steps to set up the development environment:
- Always commit changes to the `dev` branch.
- Run `npm install` from the root directory of your repository.
- Important files:
  - The file `tools/config.json` lists all the required files for build. If you add a new file you must list it here.
- Important scripts:
  - `npm run test`: Runs all of the tests.
  - `npm run update`: Updates all of the file includes based on the config file.
  - `npm run build`: Builds the releasable version of the website.