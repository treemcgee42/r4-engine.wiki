The term "renderpass" is used is many different contexts. Our definition is based on how the term is used in Vulkan:
> A renderpass is a collection of rendering operations which produce a framebuffer.

A framebuffer is a collection of _attachments_, which are closer to our intuition of an "image". For example, a framebuffer with just a single _color_ attachment is essentially a color image. The abstraction exists because framebuffers can have multiple attachments; for instance, both a color and _depth_ attachment. Having a depth attachment will allow the renderer to figure out which objects are "in front" of others, independent of the order in which those objects were drawn.

# Low-level API

The low-level API should allow explicit describing of renderpasses, but abstract away synchronization. For example, suppose
- We have two renderpasses `rp1` and `rp2`.
- `rp1` produces a color image which is used by `rp2`.

The API should look something like this:
```zig
var rp1 = Renderer::create_renderpass(.{
  primary_or_deferred = .deferred,
  // ...
});
var rp2 = Renderer::create_renderpass(.{
  primary_or_deferred = .primary,
  // ...
});
```