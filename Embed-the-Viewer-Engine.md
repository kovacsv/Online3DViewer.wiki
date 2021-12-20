It's possible to embed the Online 3D Viewer Engine in your website to show a 3D model visualization.

## Default Behavior

It is possible to self-host the viewer engine by following the steps below:
1. Download the zip file for the [latest release](https://github.com/kovacsv/Online3DViewer/releases) (o3dv_&lt;version&gt;.zip).
2. Include three.js and o3dv.js files from the zip file.
```html
<script type="text/javascript" src="three.min-<version>.js"></script>
<script type="text/javascript" src="o3dv.min-<version>.js"></script>
```
3. Initialize the viewer in the head of your document.
```html
<script type='text/javascript'>
    OV.Init3DViewerElements ();
</script>
```
4. Place div elements with model references anywhere in your page.
```html
<div class="online_3d_viewer"
    style="width: 800px; height: 600px;"
    model="models/my_model.3ds,models/my_texture.png">
</div>
```

Full code (replace version in file names based on the zip file):
```html
<!DOCTYPE html>
<html>

<head>
    <meta http-equiv="content-type" content="text/html;charset=utf-8">
    <meta name="viewport" content="width=device-width, user-scalable=no">

    <title>Online 3D Viewer</title>

    <script type="text/javascript" src="three.min-<version>.js"></script>
    <script type="text/javascript" src="o3dv.min-<version>.js"></script>
    <script type='text/javascript'>
        OV.Init3DViewerElements ();
    </script>
</head>

<body>
    <div class="online_3d_viewer"
        style="width: 800px; height: 600px;"
        model="testfiles/obj/hundred_cubes.obj,testfiles/obj/hundred_cubes.mtl"
        camera="3,1,2,0,0,0,0,0,1"
        defaultcolor="200,0,0"
        backgroundcolor="200,200,200"
        edgesettings="on,0,0,0,1">
    </div>
</body>

</html>
```

You can specify model parameters:
- **model:** Relative path to model files separated with commas.
- **camera:** Camera parameters (eye, center, up) separated with commas.
- **defaultcolor:** Default color (r, g, b) for surfaces with no material. _(Before version 0.7.16 it was called color.)_
- **backgroundcolor:** Canvas background color (r, g, b). _(Before version 0.7.16 it was called background.)_
- **edgesettings:** Edge display settings ('on'/'off', r, g, b, threshold angle). _(From version 0.8.2.)_
- **environmentmap:** Comma separated list of six images forming a texture box. _(From version 0.7.17.)_

## Customization

The `Init3DViewerElements` function has an optional callback which returns you all the underlying canvas elements and viewers. With this callback you can customize the behavior after the viewers are loaded.

```js
OV.Init3DViewerElements (function (viewers) {
    let firstViewer = viewers[0].viewer;
    firstViewer.SetBackgroundColor (new OV.Color (34, 34, 34));
});
```
