## Overview
This page details each section of style.css and includes general tips for customizing it.

## General Tips
### Psuedo-Elements
You can arbitrarily inject content onto the page using `::before` and `::after` [pseudo-elements](https://www.w3schools.com/CSS/css_pseudo_elements.asp). This is how the background slides are added to the page. You can also use them to add text or other media. One particularly interesting idea would be to inject html5 video onto the page using the `content:url();` attribute inside of a pseudo-element. 

You can be particularly annoying by injecting audio into the page as well using the same attribute. For example, you could make a div produce a sound every time it is hovered.

These elements are by default relative to their parent, but you can absolutely position them if you want. 

## Style.css
### Top Menu Bar
The first section is the MAL Control Strip. The main div here is `#mal\_control\_strip`

You can easily change the `background-color` and `background-image` attributes to suit your preferences; this will affect the entire menu bar. You can also change the non-link text color with the `color` attribute.

You can style links within the control strip with `#mal\_control\_strip a` and `#mal\_cs\_otherlinks`

The code: `#mal\_cs\_pic, #mal\_cs\_listinfo, #mal\_cs\_links {
  border-right: 0 none !important;
}` removes the vertical separators from the bar for a cleaner look, comment it out if you want them back

### Body and List-Surround
The `body` rules will apply to everything in the page unless otherwise specified. Here you can select a "backup" background image for the page which will display behind the scrolling background cards. If there is a gap in the cards you will see this background image behind it.

You can specify a custom cursor for the whole page with `cursor:url() x y, auto;`, where x and y are the width and height of the cursor, respectively. A cursor for hovered links can also be specified under `a:hover, a:visited:hover`.

The `#list-surround` div is the main container for your list. You'll need to adjust `padding-top` and `height` to fit your banner image.

### Section Headers
This section contains rules for the headers for each list section (Completed, Watching, etc...).

You'll have to mess with the alignment rules for these if you use your own custom header images (unless you use [the template](https://github.com/acm321/AnimeListStyle/blob/master/headeroutline.xcf)). The best way to do this is to use your browser's Inspect Element tool and adjust the values until each header is lined up the way you want it, then copy your new values into the css.

You can change the title fonts either individually in each div or you can make them the same using `.header_title span`