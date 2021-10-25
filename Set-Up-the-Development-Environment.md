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

The file `tools/config.json` lists all the files needed. If you create a new file add it to this list, and then run `npm run update`.

## Contribution

Always use the `dev` branch for development, and open a pull request to the `dev` branch of the original repository.
