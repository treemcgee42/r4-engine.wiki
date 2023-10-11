The term "renderpass" is used is many different contexts. Our definition is based on how the term is used in Vulkan:
> A renderpass is a collection of rendering operations which produce a framebuffer.

A framebuffer is a collection of _attachments_, which are closer to our intuition of an "image". For example, a framebuffer with just a single _color_ attachment is essentially a color image. The abstraction exists because framebuffers can have multiple attachments; for instance, both a color and _depth_ attachment. Having a depth attachment will allow the renderer to figure out which objects are "in front" of others, independent of the order in which those objects were drawn.

# Rendergraph

The low-level API should allow explicit describing of renderpasses, but abstract away synchronization. For example, suppose
- We have two renderpasses `rp1` and `rp2`.
- `rp1` produces a color image which is used by `rp2`.

The API should look something like this:
```zig
var rp1 = Renderer::create_renderpass(.{
  .primary_or_deferred = .deferred,
  // ...
});
var rp2 = Renderer::create_renderpass(.{
  .primary_or_deferred = .primary,
  .depends_on = rp1,
  // ...
});
```

Synchronization should be handled behind the scenes. 
1. Construct a dependency graph. In this example, it's just `rp1 -> rp2`.
2. For each dependency `A -> B`, create a semaphore which `A` signals and `B` waits on.
3. When traversing the graph

Implementation-wise, the dependency `rp1 -> rp2` is a GPU dependency, 
since only the GPU knows if it has finished populating the `rp1` output texture.
Thus we would implement it like this:
```zig
if (node.next != null) {
  const sem_handle = create_semaphore();
  node.signalSemaphores.append(sem_handle);
  node.next.waitSemaphores.append(sem_handle);
}
```

## Virtual resources

Because we don't expect the user to specify everything about the renderpass (e.g. synchronization objects) during creation, 
we cannot actually create the renderpass until we know all renderpasses in the frame.
In order to let the user pass around this data,
for example to indicate a dependency,
the still must hold a handle to the data they expect to be created.

## Synchronization

### Single-attachment subpass chains

Consider the following basic situation:
- `rp1` produces texture `t1` which is `rp2` depends on.

We can encapsulate this in a single Vulkan renderpass with two subpasses. We will need to create an intermediate image for `rp1` to render to and `rp2` to read from.

But this same logic works for "chains" of dependencies:
- `rp1` produces `t1`, which `rp2` depends on to produce `t2`, ..., which `rpn` depends on to produce `tn`.

We can represent this in a single Vulkan renderpass with `n` subpasses. In this particular setup, we still only need to color attachments:
`rpi` targets `a1`, which `rp_iplus1` depends on to produce `a2`, which `rp_iplus2` depends on to produce `a1`, etc.

## Caching

Initially, the engine needs to go through the command buffer and determine all the renderpasses in use. It then constructs the render graph and all associated resources, before executing.

For the most part, we can reuse the rendergraph between frames. There are a few instances in which we do need to recompile:
- Using a new set of renderpasses. This is the most expensive, essentially requiring us to recreate all resources.
- Window resize. Renderpasses and framebuffers need to be recreated, but synchronization objects do not. 

But assuming the same renderpasses are used in the next frame, we can read the next frame's renderpasses and compare it to the current rendergraph's renderpasses. If they are the same, we don't need to 