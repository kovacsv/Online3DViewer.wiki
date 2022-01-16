The code is written as javascript modules, so you need to compile it before usage. The repository is set up to use the development build everywhere, and there is a separate command to generate the production build for the engine and the website.

## Source Structure

The source contains the following folders:
* **assets**: Various assets used in the code or in other platforms.
* **libs**: External libraries used by the solution.
* **sandbox**: Various examples mostly for using the engine.
* **source**: Source code of the engine and the website.
  * **engine**: Source code of the engine. It doesn't contain any website specific code.
  * **website**: Source code of the website.
* **test**: Automatic tests for the engine itself.
* **tools**: Tools for building the library.
* **website**: Static resources for the website.

## Set up the environment

Do the following steps to set up the development environment:
* Run `npm install` from the root directory of your repository.
* Run `npm run build_dev` to generate the development version of the engine and the website.
* Run `npm start`, and then open `http://localhost:8080/website` in your browser.

## Scripts

Several scripts are available for development.

**Testing and checking:**

* `npm run test`: Runs all unit tests.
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
