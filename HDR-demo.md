The photos below are generated via [the `ultrahdr.py` script](https://github.com/albertz/playground/blob/master/ultrahdr.py).

The HDR images are only correctly displayed if your device supports it. Check [gregbenzphotography.com/hdr](https://gregbenzphotography.com/hdr/).

![hdr](https://github.com/albertz/playground/assets/59132/a5f1aaa8-2ed4-4055-991c-f9d81ad6288a)
![hdr-hampi](https://github.com/albertz/playground/assets/59132/1fc30393-6b6a-46c3-b402-1bbec277bdc5)
![hdr-pano](https://github.com/albertz/playground/assets/59132/e0dd28c2-7d14-4c3a-8613-3ecf19dbaf2b)

Here is a photo, where you can maybe see the difference in a browser which supports it (Chrome) vs one which does not (Safari):
![PXL_20240128_021737928](https://github.com/albertz/playground/assets/59132/a7e584c2-f4b3-4313-876f-58b51efed177)
(The photo itself also has HDR.)
The HDR photos are basically much brighter, and the white is more white than the common white.

High-dynamic range (HDR) is to extend the usual color range
(Standard Dynamic Range (SDR))
and usually also extends the common 8bit color depth to 10bit or more.
https://en.wikipedia.org/wiki/High_dynamic_range

Some modern displays (~2021) (e.g. MacBook M1, some OLED TVs) support HDR,
but it is still a rare feature.

There are multiple formats for HDR images, e.g.:
- OpenEXR
- AVIF
- [JPEG XT](https://en.wikipedia.org/wiki/JPEG_XT)
  embedded in [JPEG XL](https://en.wikipedia.org/wiki/JPEG_XL)
- [JPEG XR](https://en.wikipedia.org/wiki/JPEG_XR)
- Ultra HDR (used here)
  embedded in standard JPEG

Ultra HDR uses the JPEG multi-picture format (MPF).
It stores the normal SDR JPEG image as the first image,
so all existing JPEG decoders can display the normal image.
Then it stores a HDR gain map embedded in MPF
which can be used to reconstruct the HDR image.

Currently, (end of 2023), Google Chrome stable (end of 2023) supports this format.
(Another alternative in Google Chrome is AVIF.)
(Firefox currently does not support it.)

Currently, (end of 2023), Google Pixel phones can capture Ultra HDR images
(e.g. when they use night mode).

(Note, many websites, e.g. Twitter, will reencode JPEGs after you upload them,
and often they don't support Ultra HDR yet, so then it will be lost,
and you will just see the normal SDR JPEG image.)

About the Ultra HDR format:
https://developer.android.com/media/platform/hdr-image-format

> This document defines the behavior of a new file format
> that encodes a logarithmic range gain map image in a JPEG image file.
> Legacy readers that don't support the new format read and display
> the conventional low dynamic range image from the image file.
> Readers that support the format combine the primary image
> with the gain map and render a high dynamic range image on compatible displays.

To use the simple script here, for preparation:

* First, build this: https://github.com/google/libultrahdr
* Make sure FFMpeg is installed

This script does nothing fancy: It just upscales the input JPEG color range
(FFmpeg does that here currently) and then encodes the HDR gain map
using Google's Ultra HDR encoder (libultrahdr).
The effect is that the image will display brighter on HDR displays.

Some related issues:
https://github.com/ImageMagick/ImageMagick/issues/6377
https://github.com/libvips/libvips/issues/3799