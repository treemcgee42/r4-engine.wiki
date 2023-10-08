## Motivation

Having a custom command buffer has advantages beyond abstracting away API details (for example, Vulkan's command buffer). Importantly, it allows us to analyze and optimize the ordering of commands. To a user of the low-level renderer, the benefit of this will not be so apparent. 

But at a higher level, imagine the following situation: 
- There are three objects in the scene.
- `object1` and `object3` have `materialA`, while `object2` has `materialB`.

We would like the interface for drawing these to be as simple as:
```
renderer.draw(object1);
renderer.draw(object2);
renderer.draw(object3);
```
Without any optimizations, however, we would end up submitting commands like this:
1. Bind `materialA` pipeline.
2. Draw `object1`.
3. Bind `materialB` pipeline.
4. Draw `object2`.
5. Bind `materialA` pipeline.
6. Draw `object3`.

But we want to be able to analyze the draw requests from the user and actually submit these commands:
1. Bind `materialA` pipeline.
2. Draw `object1` and `object3` in a single draw call.
3. Bind `materialB` pipeline.
4. Draw `object2`.
One can imagine the benefits of doing this become more pronounced in a scene with many more objects.

## Optimizations

### Pipeline and draw call batching

There is a command to bind a pipeline, followed by draw calls with respect to that pipeline. Try to bind a particular pipeline only once. Within that pipeline, try to combine vertex buffers etc. and dispatch a single draw call.