This document guides you through the process of creating a new importer.

1. [[Set Up the Development Environment]]
1. Create a new importer file in the `source/import` folder.
1. Add the new file to the `tools/config.json` file, and run `npm run update`.
1. Implement the importer based on one of the existing ones.
1. Add the new importer at the end of the `importers` list in the `source/import/importer.js` file.

An importer class should be inherited from the `OV.ImporterBase` class, and it should implement the following methods:
- `CanImportExtension`: Returns true if the extension can be imported by this importer, false otherwise.
- `GetKnownFileFormat`: Returns the list of file formats used by the importer.
- `GetUpDirection`: Returns the preferred up direction for this kind of file.
- `ClearContent`: If the importer has an internal state, references should be cleared here. This is called before and after the import.
- `ResetContent`: If the importer has an internal state, it should be set back to an initial state here. This is called before the import.
- `ImportContent`: This is the main code for importing the file.
