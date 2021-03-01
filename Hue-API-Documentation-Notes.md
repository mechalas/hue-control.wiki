A list of issues, errors, and notes about the Hue API documentation.

# Scenes

## Create Scene (/api/*username*/scenes)

### Errors

The API documentation implies that you can set a transition time for a scene as a whole:

> Note that you can also create scenes with a transition time which will be used when the scene is recalled. e.g.
> 
> `{"name":"Romantic dinner", "lights":["1","2"], "recycle":true, "transitiontime":50}`

This cannot be combined with scenes that specify a light state. It's possible that this was only supported for v1 scenes where the light states were stored in the cloud.