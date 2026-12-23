# image

Pictures: read from PNG, JPEG, BMP, TGA and more, made from colours, compressed in blocks for the GPU, and written as PNG. Built on stb_image.

A package for [som](https://github.com/Somfic/som). Name it in your `@package.som`:

```som
Package { name: "game", uses: [package("image", "0.1")] }
```

Then `use image`. The doc at the top of `image.som` has an example.
