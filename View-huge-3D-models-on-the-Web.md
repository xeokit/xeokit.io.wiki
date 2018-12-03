The xeokit SDK is able to load and render models that contain very large numbers of objects, making it suitable for real-world applications in BIM and CAD, where models are typically very highly detailed.

It achieves this through custom plugins for xeogl V1.0.

````BigModel```` is a custom xeogl component that represents large models using a lightweight scene representation that stores their geometry purely on the GPU in compressed (quantized) form, while rendering them using a combination of instancing and geometry batching. The result is less memory pressure within the browser and faster rendering  performance.

````BigGLTFModel```` extends ````BigModel```` to load glTF models.

````BigGLTFModelsPlugin```` integrates the above two component types into a ````Viewer````.  

````javascript
/*
 * A minimal app that views a huge glTF file.
 */
import {Viewer} from "../../../src/viewer/Viewer.js";
import {GLTFBigModelsPlugin} from "../../../src/viewer/plugins/GLTFBigModelsPlugin/GLTFBigModelsPlugin.js";
import {AxisGizmoPlugin} from "../../../src/viewer/plugins/AxisGizmoPlugin/AxisGizmoPlugin.js";

export default class HugeGLTFViewerApp {

    constructor(cfg) {
    }

    start() {

        const viewer = new Viewer({
            canvasId: "glcanvas"
        });

        new GLTFBigModelsPlugin(viewer, {id: "gltf"});
        new AxisGizmoPlugin(viewer, {id: "axis", size: [250, 250]});

        const model = viewer.plugins["gltf"].load({
            id: "./../../models/gltf/modern_office/scene.gltf",
            src: this.src,
            edges: true
        });

        viewer.scene.camera.orbitPitch(20);

        model.on("loaded", () => {
            viewer.cameraFlight.flyTo(model);
        });
    }
}

new HugeGLTFViewerApp().start();
````