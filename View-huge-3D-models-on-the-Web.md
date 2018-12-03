The xeokit SDK is able to load and render models that contain very large numbers of objects, making it suitable for real-world applications in BIM and CAD, where models are typically very highly detailed.

It achieves this through custom plugins for xeogl V1.0.

````BigModel```` is a custom xeogl component that represents large models using a lightweight scene representation that stores their geometry purely on the GPU in compressed (quantized) form, while rendering them using a combination of instancing and geometry batching. The result is less memory pressure within the browser and faster rendering  performance.

````BigGLTFModel```` extends ````BigModel```` to load glTF models.

````BigGLTFModelsPlugin```` integrates the above two component types into a ````Viewer````.  
