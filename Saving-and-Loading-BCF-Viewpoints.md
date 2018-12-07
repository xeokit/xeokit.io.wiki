The BIM Collaboration Format (BCF) is a buildingSMART standard that defines an interface for exchanging information between BIM software systems, usually to raise issues, provide answers and make comments about a building model.  

In this tutorial you'll learn how to use the xeokit SDK's [BCFViewpointsPlugin](http://xeokit.io/docs/class/viewer/plugins/BCFViewpointsPlugin/BCFViewpointsPlugin.js~BCFViewpointsPlugin.html) to save a JSON BCF viewpoint from one [Viewer](http://xeokit.io/docs/class/viewer/Viewer/Viewer.js~Viewer.html), and then load it into a second Viewer.

The BCFViewpointsPlugin conforms to the [BCF Version 2.1](https://github.com/buildingSMART/BCF-API) specification.

## Saving a viewpoint

In the first example, we'll use a [GLTFModelsPlugin](http://xeokit.io/docs/class/viewer/plugins/GLTFModelsPlugin/GLTFModelsPlugin.js~GLTFModelsPlugin.html) to load a model from a glTF file, then once that model has loaded, we'll arrange the camera, select a couple of elements, then use the BCFViewpointsPlugin to save a viewpoint.

````javascript
import {Viewer} from "../../../src/viewer/Viewer.js";
import {GLTFModelsPlugin} from "../../../src/viewer/plugins/GLTFModelsPlugin/GLTFModelsPlugin.js";
import {BCFViewpointsPlugin} from "../../../src/viewer/plugins/BCFViewpointsPlugin/BCFViewpointsPlugin.js";

// Create a xeokit Viewer
const viewer = new Viewer({
   canvasId: "myCanvas"
});

// Add a GLTFModelsPlugin
const glTFModels = new GLTFModelsPlugin(viewer);

// Add a BCFViewpointsPlugin
const bcfViewpoints = new BCFViewpointsPlugin(viewer);

// Load a glTF model
const model = glTFModels.load({
   id: "myModel",
   src: "./../../models/gltf/schependomlaan/schependomlaan.gltf",
   edges: true
});

// When the model has loaded, arrange the camera and save a BCF viewpoint
model.on("loaded", () => {
    viewer.scene.camera.orbitPitch(20);
    viewer.cameraFlight.flyTo(model);

    const viewpoint = bcfViewpoints.getViewpoint();
    console.log(JSON.stringify(viewpoint, null, "\t"));
});
````

## Loading a viewpoint