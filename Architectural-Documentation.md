## Modules

The code is separated into two logical parts: the engine and the website.

### Engine

The main goal of the engine to provide a reusable 3D model viewer functionality. The engine contains all the import, export, and visualization logic, and it is designed to be embedded in any website. The engine depends on some third-party libraries, the most important one is [three.js](https://github.com/mrdoob/three.js/).

### Website

The website contains all the code for the web application that you see at [3dviewer.net](https://3dviewer.net). The website uses the engine under the hood, this module contains only the codes that needed for the web application to work.

## Model Types

The most important architectural choice is the presence of the internal model format. Every 3D model is converted to the internal format, and it's converted to the three.js model format. This makes available for all the functionality to be independent of the format of the input model.

![model_types](https://user-images.githubusercontent.com/2034315/164751527-96c45d8e-4a55-47f6-8264-93f0e6af3c0a.png)
