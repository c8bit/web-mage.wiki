v0.1.0
------
* Initial version, optimizes images based on provided formats. Runs from CLI and in python

v0.1.1
------
* Fixed a bug where height and width dimensions were swapped in some calculations
* Added the `max_dimension` property, which allows you to dictate the size of the largest dimension regardless of whether it is height or width.

v0.2.0
------
* Added support for images with rotations in their exif metadata. Rotations are now reflected properly in optimized images.
