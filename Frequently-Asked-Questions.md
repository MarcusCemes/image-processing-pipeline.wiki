## Table of Contents

- [Difference between a *single* export and a *multiple* export](#difference-between-a-single-export-and-a-multiple-export)

### Difference between a *single* export and a *multiple* export

At the time of making Responsive Image Builder, SHARP (and libvips respectively) have very basic support for vector graphics, such as SVG. Vector graphics are different in the way they store image information. Unlike most image formats (JPEG, PNG, WebP, TIFF, ...) that store data for each pixel, vector graphics contain mathematical paths and coordinates, describing primitive shapes, giving them the ability to be displayed at any resolution. The very nature of vector graphics means that they don't really need resizing or converting, and so don't need to pass through SHARP at all, which actually damages them by converting vector images into pixels, therefore losing all of their advantages.

For these types of images, RIB supports the disabling of the `resize` option, effectively passing-through the original image and leaving their content untouched. Images such as these will be referred to as "single" type exports in the README and the manifest file, as they result in a single "pure" file from the source. "Multiple" type exports, on the other hand, go through SHARP, are converted, resized, converted into WebP, etc.

SVG images can still be optimized without rasterization using the `optimize` option, which does it's best to compress information such as coordinate precision, unnecessary tags, attributes, etc.