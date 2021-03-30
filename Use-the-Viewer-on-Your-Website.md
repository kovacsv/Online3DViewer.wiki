It is possible to self-host the viewer by following the steps below:
1. Download the [latest release](https://github.com/kovacsv/Online3DViewer/releases).
2. Include three.js and o3dv.js files.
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
     width="400" height="300"
     model="models/my_model.3ds,models/my_texture.png"
     camera="-1.5,-3.0,2.0,0,0,0,0,0,1">
</div>
```

You can specify model parameters:
- **model:** Relative path to model files separated with commas.
- **camera:** Camera parameters (eye, center, up) separated with commas.
