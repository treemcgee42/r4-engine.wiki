# Pipelines

Pipelines are objects describing a trip through a traditional rendering pipeline.

# Pipeline system

The creation of pipelines is expensive, and should not be done every frame. 
For our mid-level renderer API we want to cache and retrieve them as necessary.
To be able to do so, we should sensibly hash the components which make a pipeline
distinct. For instance:
- vertex/fragment shaders
- drawing topology (e.g. triangle list)
- front-face orientation

APIs like Vulkan also have *pipeline layouts*, which may further be reused between 
pipelines. So we should be able to hash a subset of the above to key into the 
layout cache.
