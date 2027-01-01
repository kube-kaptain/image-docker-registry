# Image Docker Registry

The official Docker Registry image retagged for stable use within builds.


## Rationale

A build sometimes needs a registry of its own for a short while. Making a
multi-platform manifest list with docker is one such time: the per-platform
images have to be in a registry before the list can be made from them, and a
registry on the build machine lets that happen, and the list's digest be known,
before anything reaches a real one.

Docker pushes an upstream tag such as `3.1.5` again whenever it rebuilds the
image. Projects that try to pin that tag with a digest and verify the two
actually match fail on a mismatch when that happens. A tag of this image is
pushed once and never again.


## Versioning

The version is the registry's own, from `sourceTag` in `KaptainPM.yaml`, plus a
build counter: `3.1.5` produces `3.1.5.1`, `3.1.5.2`, etc.

`sourceTag` is the upstream tag with the digest of the image to retag on the
end of it. To take in what upstream has rebuilt, set that digest to the one
the tag names now. To move to a newer registry, change the tag and the digest
together.


## Platforms

`linux/amd64` and `linux/arm64`.


## Consumption

As with all publicly available images, it is okay to use this when getting
started. Once up and running, mirror it yourself, or fork this repo and build
it under your own control.
