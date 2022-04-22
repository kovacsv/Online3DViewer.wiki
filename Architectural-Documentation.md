## Modules

The code is separated into two logical parts: the engine and the website.

### Engine

The main goal of the engine to provide a reusable 3D model viewer functionality. The engine contains all the import, export, and visualization logic. It is designed to be embedded in any website. It depends on some third-party libraries, the most important one is [three.js](https://github.com/mrdoob/three.js/).

### Website

The website contains all the code for the web application that you see at [3dviewer.net](https://3dviewer.net). The website uses the engine under the hood, it contains only the codes that needed for the web application to work.