At the moment the setup differs on the master and the dev branch. Later the dev workflow will apply to all branches.

# Master Branch

## Set up environment

Run `npm install` from the root directory of your repository.

## Try out the code

Run `npm start`, and then open `http://localhost:8080/website` in your browser.

## Scripts

- `npm start`: Starts a local webserver for development.
- `npm run test`: Runs all of the tests.
- `npm run update`: Updates all of the file includes based on the config file.
- `npm run build`: Builds the releasable version of the website.
- `npm run svg`: Generates the icon font from the svg icons.

## File handling

The file `tools/config.json` lists all the files needed. If you create a new file add it to this list, and then run `npm run update` to update the included file list in every html file.

# Dev Branch

The code is written as javascript modules, so you need to compile it before usage. The repository is set up to use the development build everywhere, and there is a separate command to generate the production build for the engine and the website.

## Set up the environment

Do the following steps to set up the development environment:
* Run `npm install` from the root directory of your repository.
* Run `npm run build_dev` to generate the development version of the engine and the website.
* Run `npm start`, and then open `http://localhost:8080/website` in your browser.

## Scripts

Several scripts are available during development.

**Testing and checking:**

* `npm run test`: Runs the unit tests.
* `npm run lint`: Runs eslint on the codebase.

**Creating releasable package:**

* `npm run create_package`: Generates the production version of the engine and the website.
* `npm run create_dist`: Generates the production version of the engine and the website, and runs all the possible checks.

**Build types:**

* `npm run build_dev`: Builds the development version of the engine and the website.
* `npm run build_engine_dev`: Builds the development version of the engine.
* `npm run build_engine_prod`: Builds the production version of the engine.
* `npm run build_website_dev`: Builds the development version of the website.
* `npm run build_website_prod`: Builds the production version of the website.

**Helper scripts:**
* `npm run generate_icon_font`: Generates the icon font from the content of the `assets/icons` folder.
* `npm run update_engine_exports`: Generates a file that contains all the exported symbol to build the engine.
