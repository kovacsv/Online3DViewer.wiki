It is possible to self-host the viewer by following the steps below:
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
    model="models/my_model.3ds,models/my_texture.png"
    camera="-1.5,-3.0,2.0,0,0,0,0,0,1">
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
        color="200,0,0"
        background="200,200,200">
    </div>
</body>

</html>
```

You can specify model parameters:
- **model:** Relative path to model files separated with commas.
- **camera:** Camera parameters (eye, center, up) separated with commas.
- **color:** Default color (r, g, b) for surfaces with no material.
- **background:** Canvas background color (r, g, b).
