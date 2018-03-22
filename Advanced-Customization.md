## Overview
This page details each section of style.css and includes general tips for customizing it.

## General Tips
### Psuedo-Elements
You can arbitrarily inject content onto the page using `::before` and `::after` [pseudo-elements](https://www.w3schools.com/CSS/css_pseudo_elements.asp). This is how the background slides are added to the page. You can also use them to add text or other media. One particularly interesting idea would be to inject html5 video onto the page using the `content:url();` attribute inside of a pseudo-element. 

These elements are by default relative to their parent, but you can absolutely position them if you want. 

## Style.css
### Top Menu Bar
The first section is the MAL Control Strip. The main div here is `#mal\_control\_strip`

You can easily change the `background-color` and `background-image` attributes to suit your preferences; this will affect the entire menu bar. You can also change the non-link text color with the `color` attribute.

You can style links within the control strip with `#mal\_control\_strip a` and `#mal\_cs\_otherlinks`

The code: `#mal\_cs\_pic, #mal\_cs\_listinfo, #mal\_cs\_links {
  border-right: 0 none !important;
}` removes the vertical separators from the bar for a cleaner look, comment it out if you want them back.

### Body and List-Surround
The `body` rules will apply to everything in the page unless otherwise specified. Here you can select a "backup" background image for the page which will display behind the scrolling background cards. If there is a gap in the cards you will see this background image behind it.

You can specify a custom cursor for the whole page with `cursor:url() x y, auto;`, where x and y are the width and height of the cursor, respectively. A cursor for hovered links can also be specified under `a:hover, a:visited:hover`.

The `#list_surround` div is the main container for your list. You'll need to adjust `padding-top` and `height` to fit your banner image.

### Section Headers
This section contains rules for the headers for each list section (Completed, Watching, etc...).

You'll have to mess with the alignment rules for these if you use your own custom header images (unless you use [the template](https://github.com/acm321/AnimeListStyle/blob/master/headeroutline.xcf)). The best way to do this is to use your browser's Inspect Element tool and adjust the values until each header is lined up the way you want it, then copy your new values into the css.

You can change the title fonts either individually in each div or you can make them the same using `.header_title`

If you don't want to use different images for each header, you can remove the specific section rules and only use `.header_title`.
Example:
```css
.header_title {
  background:url(http://i.imgur.com/QwO70om.png); 
  color:#f9f8d8;
  font-family: Goudy Old Style,Garamond,Big Caslon,Times New Roman,serif;
  font-size:30px;
  height:35px;
  padding-top:0px;
  padding-bottom:6px;
  border-radius:5px;
  box-shadow: 0px 0px 12px 2px rgba(0, 0, 0, 0.41);
  margin-bottom: 5px;		
  width:180px!important;
  text-align:center;
}
```

### Table Styles
The Table Styles section includes miscellaneous rules for styling the list table itself. This also includes the styling for the navbar with table sub-section links.

Of particular interest are the `.td1` and `.td2` selectors. These select odd- and even-numbered table rows, respectively, allowing you to use different styles for each. Using a different background for each of these is recommended for to increase table readability as it helps distinguish each row from the next.

### "More" Button Removal
This section removes the "More" button from each list entry. Get rid of this section if you want that button back.

### Static Slides
This section includes injected images using pseudo-elements which we want to be static relative to the list (scroll at the same speed). By default the only thing here is the banner image, contained in the `list_surround::before` pseudo-element.

The `left` attribute is by default used to center the image; divide your image's width by two for use in the `calc(50% - <x>px)`. Fine-tune this number using the inspector for non-centered images which need to be lined up differently.

### Background Slides
This section is for the parallax scrolling effect. Each background slide is given a different `transform` attribute which changes its perspective. `translateZ()` pushes the images away from (negative values) or closer to (positive values) the screen. The list itself is used as the perspective reference; if you give anything here a positive `translateZ()` value it will appear to be in front of the list.

The `scale()` attribute should be equal to negative the value of `translateZ()` plus one. For example, if you set `translateZ(-4px)`, then your `scale()` should be `-(-4) + 1 = 5`.  

If you do change the perspective of a slide, make sure that it overlaps correctly with other slides using the `z-index` attribute. An element with a higher `z-index` will be rendered in front of an element with a lower `z-index`.

The heights of these images are chosen arbitrarily and should be adjusted to fit the length of your list.

The `top` attribute adjusts how far down the page each image is when scrolled to the top. Each of these values is calculated by multiplying the desired visible value (what you see on the screen) by the `scale()` of the image. For example, if you want your image to start 2000 pixel from the top of the page, and the image's `scale()` is set to `4`, then you need to set `top` to `4 * 2000px = 8000px`.

An easy way to determine good values for `height` and `top` is using the inspector while scrolling up and down the page. When you scroll to the bottom of an image, there should be no gap between it and the next. If there is, try making the `top` of the second image a lower value, or increase the `height` of the first image.

The final image in this section is the _bottom image_, contained in the `list_surround::after` pseudo-element. This one is tied to the bottom of the list, specifically the `#copyright` div. When you scroll to the bottom of the list, it will always be at the same position relative to the end of the list, no matter how long your list gets. It therefore acts as a sort of bookend image - if you are getting a gap between this image and the one before it, you may want to increase either of the images' `height`s to fill the gap.

### Code for Making Hovered Elements Move Over and Get a Prefix Block Thing
This section does exactly what the title says. When you hover a table row on the list, it indents the row and inserts a block of color (or an image!) right before it to indicate what row you're hovering. 

You can change the color of this block with the `background-color` attribute under `tr:hover .td1:nth-of-type(1)::before,tr:hover .td2:nth-of-type(1)::before, tr:hover .category_totals::before`.

To adjust the size of this block, set `padding-left` under `#list_surround > :not(.header_cw):not(.header_completed):not(.header_onhold):not(.header_dropped):not(.header_ptw) + table:hover:not(:first-of-type):not(.header_cw):not(.header_completed):not(.header_onhold):not(.header_dropped):not(.header_ptw)` to the desired width, then set `width` under `tr:hover .td1:nth-of-type(1)::before,tr:hover .td2:nth-of-type(1)::before, tr:hover .category_totals::before` to the same value.

To adjust the transition speed, simply alter the `transition` attribute under `tr:hover .td1:nth-of-type(1)::before,tr:hover .td2:nth-of-type(1)::before, tr:hover .category_totals::before` and `.td1:nth-of-type(1)::before,.td2:nth-of-type(1)::before, .category_totals::before`. These can be different values as desired.

### Miscellaneous
This section contains a few random rules that you probably don't need to touch and adds a link to this github repository to the `#copyright` section.
