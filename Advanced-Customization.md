## Overview
This page details each portion of style.css and includes general tips for customizing it.

## Style.css
### Top Menu Bar Customization
The first section is the MAL Control Strip. The main div here is `#mal\_control\_strip`

You can easily change the `background-color` and `background-image` attributes to suit your preferences; this will affect the entire menu bar. You can also change the non-link text color with the `color` attribute.

You can style links within the control strip with `#mal\_control\_strip a` and `#mal\_cs\_otherlinks`

The code: `#mal\_cs\_pic, #mal\_cs\_listinfo, #mal\_cs\_links {
  border-right: 0 none !important;
}` removes the vertical separators from the bar for a cleaner look, comment it out if you want them back



