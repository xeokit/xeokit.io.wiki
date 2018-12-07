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

The JSON BCF viewpoint looks like this:

````json
{
  "perspective_camera": {
    "camera_view_point": {
      "x": 35.400001525878906,
      "y": 21.899999618530273,
      "z": 12.100000381469727
    },
    "camera_direction": {
      "x": 10.979999542236328,
      "y": 5.820000171661377,
      "z": -11.229999542236328
    },
    "camera_up_vector": {
      "x": -0.3100000023841858,
      "y": 0.8999999761581421,
      "z": -0.28999999165534973
    },
    "field_of_view": 60
  },
  "orthogonal_camera": {
    "camera_view_point": {
      "x": 35.400001525878906,
      "y": 21.899999618530273,
      "z": 12.100000381469727
    },
    "camera_direction": {
      "x": 10.979999542236328,
      "y": 5.820000171661377,
      "z": -11.229999542236328
    },
    "camera_up_vector": {
      "x": -0.3100000023841858,
      "y": 0.8999999761581421,
      "z": -0.28999999165534973
    },
    "view_to_world_scale": 1
  },
  "lines": [],
  "bitmaps": [],
  "clipping_planes": [],
  "components": {
    "visibility": {
      "view_setup_hints": {
        "spaces_visible": false,
        "space_boundaries_visible": false,
        "openings_visible": false
      },
      "exceptions": [],
      "default_visibility": true
    },
    "selection": [
      {
        "ifc_guid": "product-02861bf2-e483-4e51-a3fc-36cb22c99aea-body",
        "originating_system": "xeogl",
        "authoring_tool_id": "xeogl"
      },
      {
        "ifc_guid": "product-82319b0c-466b-442f-be28-094b3a43dd9b-body",
        "originating_system": "xeogl",
        "authoring_tool_id": "xeogl"
      }
    ]
  },
  "snapshot": {
    "snapshot_type": "png",
    "snapshot_data": "data:image/png;base64,iVBORw0KG..."
  }
}
````
## Loading a viewpoint