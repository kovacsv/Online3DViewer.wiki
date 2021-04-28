This document guides you through the process of creating a new exporter.

1. [[Set Up the Development Environment]]
1. Create a new exporter file in the `source/export` folder.
1. Add the new file to the `tools/config.json` file, and run `npm run update`.
1. Implement the exporter based on one of the existing ones.
1. Add the new exporter at the end of the `exporters` list in the `source/export/exporter.js` file.

An exporter class should be inherited from the `OV.ExporterBase` class, and it should implement the following methods:
- `CanExport`: Returns true if the format and extension can be exported by this exporter, false otherwise.
- `ExportContent`: This is the main code for exporting the file.
