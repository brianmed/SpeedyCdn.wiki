# Summary

For both disk and s3 images, multiple image operations are supported.  Every image operation is given via query parameters.  For example,  the below curl command will download tux.png and resize the width and height using the given query parameter "resize.WH=800x800".

```bash
$ curl 'http://IP:80/v1/images/tux.png?resize.WH=800x800'
```

So, accessing "http://IP:80/v1/images/tux.png?resize.WH=800x800" in the browser will retrieve tux.png from the Origin, resize on the Edge, and display in the browser.

# Pipelines

An image operation can be specified multiple times in the same set of query parameters.  For example, a label can be specified multiple times for placing multiple strings on the image.  Here is a specific example "?label.Text=Tux&label.OutlineColor=Purple&label.Text=Rocks&label.Gravity=SouthEast".

The pipeline knows when to start a new image operation when all required parameters and optional parameters for a specific operation have been specified.  So, the ordering is required parameters first, then optional parameters.  Once the next required parameter is found, then a new operation in the pipeline starts.

# Supported Operations

## border

**Required**
 
`border.Color`

Either a human readable color is provided (such as Purple and Yellow) or rgb, rgba, rrggbb, or rrggbbaa.

`border.Thickness`

Four integers provided in the following format: ##,##,##,##

They represent the left, top, right, and bottom lengths.

**Optional**

`border.Placement`

Either the word "Extend" or "Overlay".

Extend will create a larger image with the provided Color and Thickness.

Overlay will place the border over the current image.

Extend is the default.

## crop

**Required**

`crop.WH`

The width and height for the crop.  For example, "500x500".

`crop.XY`

Coordinate where crop starts.  Specified as "100x100".

**Optional**

None

## flip

Changes the orientation of the image by flipping Horizontally, Vertically, or not at all.

**Required**

`flip.Mode`

One of "Horizontal", "None", or "Vertical".

## label

Adds a text label to the image.  Also called a watermark by some.

**Required**

`label.Text`

The actual string burned onto the image.

**Optional**

`label.FontName`

Which font should be used.  Arial is the default.

`label.FontStyle`

The specific style for the font.  Currently, only one can be applied.  The valid values are Bold, BoldItalic, Italic, Regular.

The default is Regular.

`label.FontSize`

The size of the font.  Default is 18.

`label.TextColor`

The color for the font used by the text.  

Either a human readable color is provided (such as Purple and Yellow) or rgb, rgba, rrggbb, or rrggbbaa.

`label.OutlineColor`

The color for the outline around the text.  If not specified, then no outline.

Either a human readable color is provided (such as Purple and Yellow) or rgb, rgba, rrggbb, or rrggbbaa.

`label.OutlineSize`

The size of the outline around the text.

Default is 1.

`label.Gravity`

Where on the image the anchor coordinate is.  Can be one of "Center", "North", "NorthEast", "East", "SouthEast", "South", "SouthWest", "West", "NorthWest".

## replacecolor

Translates a specific color (or Transparent) into a new color.

**Required**

`replacecolor.OldColor`

The original color in the image that will be replaced.  Can be Transparent.

Either a human readable color is provided (such as Purple and Yellow) or rgb, rgba, rrggbb, or rrggbbaa.

`replacecolor.NewColor`

The replacement color.  Can be Transparent.

Either a human readable color is provided (such as Purple and Yellow) or rgb, rgba, rrggbb, or rrggbbaa.

**Optional**

`replacecolor.Difference`

How "far apart" the colors can be and still be replaced.

## resize

Takes an image and changes the width and height into the specified lengths.

**Required**

`resize.WH`

The particular width and height of the image after resizing.

## rotate

Spins the image like punching a pencil through a piece of paper and rotating clockwise.

**Required**

`rotate.Mode`

Which method should be used for rotating.  Can be  None, Rotate180, Rotate270, Rotate90.

**Optional**

None

## smartcrop

Finds an interesting region and crops there.  Pretty cool when it works.

**Required**

`smartcrop.WH`

Desired width and height for the cropping.

Currently, png and jpeg have been tested.