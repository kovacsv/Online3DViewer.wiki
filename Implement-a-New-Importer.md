This document guides you through the process of creating a new importer.

1. [[Set Up the Development Environment]]
1. Create a new importer file in the `source/import` folder.
1. Add the new file to the `tools/config.json` file, and run `npm run update`.
1. Implement the importer based on one of the existing ones.
1. Add the new importer at the end of the `importers` list in the `source/import/importer.js` file.