# Summary

For both disk and s3 images, multiple image operations are supported.  Every image operation is given via query parameters.  For example,  the below curl command will download tux.png and resize the width and height using the given query parameter "resize.WH=800x800".

```bash
$ curl 'http://IP:80/v1/images/tux.png?resize.WH=800x800'
```

So, accessing "http://IP:80/v1/images/tux.png?resize.WH=800x800" in the browser will retrieve tux.png from the Origin, resize on the Edge, and display in the browser.

# Supported Operations

**Required**
 
`border.Color`

    Either a human readable color is provided (such as Purple and Yellow) or rgb, rgba, rrggbb, or rrggbbaa.

`border.Thickness`

    Four integers provided in the following format: ##,##,##,##

    They represent the left, top, right, and bottom lengths.

## Optional

`border.Placement`

    Either the word "Extend" or "Overlay".

    Extend will create a larger image with the provided Color and Thickness.

    Overlay will place the border over the current image.

    Extend is the default.

* crop
* flip
* label
* replacecolor
* resize
* rotate
* smartcrop

Currently, png and jpeg have been tested.