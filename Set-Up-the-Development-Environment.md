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

The code is written as javascript modules, so you need to compile it before usage.

## Set up environment

Run `npm install` from the root directory of your repository.

## Build the code 
Run `npm run build_dev` to generate the development version of the engine and the website. By default this build is used by the website, and every examples in the sandbox folder.

## Try out the website

Run `npm start`, and then open `http://localhost:8080/website` in your browser.

## Scripts

- `npm run test`: Runs the unit tests.
- `npm run lint`: Runs eslint on the codebase.
- `npm run create_package`: Generates the production version of the engine and the website. This is the recommended way to release your modifications.
- `npm run create_dist`: Same as the above, but runs all of the possible checks. This should be run before every release.
- `npm run build_dev`: Builds the development version of the engine and the website.
- `npm run build_engine_dev`: Builds the development version of the engine.
- `npm run build_engine_prod`: Builds the production version of the engine.
- `npm run build_website_dev`: Builds the development version of the website.
- `npm run build_website_prod`: Builds the production version of the website.
