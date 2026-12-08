# Rslidy Slide Creator Guide

Rslidy is distributed as a JavaScript file and a CSS file. Both must be
included in the `<head>` of your slide deck. You may use either the
regular (unminified) files or the minified variants. The unminified
variants are preferable during development because they are easier to
inspect and debug, while the minified variants reduce file size for
deployment.




## 1. Overall Structure

To create a presentation with Rslidy, include the CSS and JavaScript and
write each slide as a `<section>` (recommended) or as a
`<div class="slide">` element.
The JavaScript is typically loaded as an ES module (ESM).

```html
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1"/>

  <title>Rslidy deck</title>

  <link rel="stylesheet" href="rslidy.min.css"/>
  <script type="module" src="rslidy.min.js"></script>
</head>
```

A minimal slide deck containing two slides:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1"/>
  <title>Rslidy deck</title>

  <link rel="stylesheet" href="rslidy.min.css"/>
  <script type="module" src="rslidy.min.js"></script>
</head>

<body>

<section>
  <h1>Welcome!</h1>
</section>

<section>
  <h1>Slide Heading</h1>
  <ul>
    <li>First point</li>
    <li>Second point</li>
    <li>Third point</li>
  </ul>
</section>

</body>
</html>
```





## 2. Incremental Display of List Items

To reveal list items one at a time, apply the class
`rslidy-incremental` to an unordered (`<ul>`) or ordered (`<ol>`) list.

```html
<section>
  <h1>Incremental List</h1>
  <ul class="rslidy-incremental">
    <li>First point</li>
    <li>Second point</li>
    <li>Third point</li>
  </ul>
</section>
```






## 3. Slide Transitions

Rslidy supports four different slide transition styles. The chosen
transition is set by adding a class to the `<body>` element and applies
to the entire slide deck.
```html
<body class="unanimated">
```

The animation classes are:

- `slidein` (default)
- `zoom`
- `fade`
- `unanimated`

If you provide your own theme, ensure it does not override or conflict
with these animation classes.






## 4. Images and the Image Viewer

Images can be included using the `<img>` element. Rslidy attaches an
image viewer to images by default, enabling pan and zoom interactions
via mouse, keyboard, or on-screen controls.

A typical figure pattern:

```html
<section>
  <h1>Image Example</h1>

  <figure>

    <img src="images/example.png"
      alt="Descriptive alternative text" />

    <figcaption>
      Keep captions concise and include credits where required.
    </figcaption>

  </figure>
</section>
```

SVG images can be included in the same way by using the standard HTML
`<img>` element. Authors should ensure that SVG files define intrinsic
dimensions, for example via a `viewBox`, or explicitly set a width or
height on the `<img>` element.

SVG images can be given the `rslidy-svg` class to constrain their
dimensions while preserving their aspect ratio.

By default, SVG images are automatically colour-inverted when the
system uses a dark colour scheme. If an SVG already supports dark
mode or should retain its original colours, use the
`rslidy-no-dark-invert` class.

```html
<body>
  <section>
    <h1>SVG Image Demo</h1>

    <img src="images/this-is-ia.svg"
      alt="This is IA"
      style="width:30em;height:auto;" />

  </section>
</body>
```

Rslidy provides two optional helper classes for laying out images and
videos:

- `rslidy-images`: Displays media elements in a centred, wrapping flex
  layout. Images and videos have a maximum height of `15em`.

- `rslidy-tall-images`: Displays larger media elements in a centred,
  wrapping flex layout. Images and videos have a maximum height of
  `22em`.

Both classes preserve the aspect ratio of media content and allow
multiple media elements to be arranged within the same container.
They do not enforce a fixed container aspect ratio.


### 4.1 Disabling the Image Viewer

The image viewer is automatically associated with images in the
slide deck.

To disable the image viewer for an individual image, add the
`disable-image-viewer` class to the image element.

```html
<img class="disable-image-viewer"
     src="images/example.jpg"
     alt="Example image."/>
```

## 5. Responsive Images

Rslidy supports responsive slide layouts, but the slide creator remains
responsible for providing responsive media assets. Two common patterns
are art direction with the `<picture>` element and resolution switching 
with the `srcset`/`sizes` attributes.




### 5.1 Responsive Image Art Direction

Use the `<picture>` element to deliver different crops for different 
viewport sizes.
The `<picture>` element can also be wrapped in the classes
`rslidy-tall-images` or `rslidy-images` to put it inside one of
Rslidy’s predefined media containers.
```html
<section>
  <h1>Responsive Image (Art Direction)</h1>

  <figure>
    <picture>
      <source media="(max-width: 40rem)"
              srcset="images/graz-uhrturm-narrow.jpg">
      <source media="(max-width: 80rem)"
              srcset="images/graz-uhrturm-medium.jpg">
      <img src="images/graz-uhrturm.jpg"
           alt="Graz Clock Tower in multiple crops.">
    </picture>

    <figcaption>
      This example uses the <code>&lt;picture&gt;</code> element to
      switch image crops depending on the viewport width.
    </figcaption>
  </figure>
</section>
```



### 5.2 Responsive Image Resolution Switching

Use the `srcset` and `sizes` attributes so the browser selects an 
appropriate image  resolution based on viewport size and display 
density.

```html
<section>
  <h1>Responsive Image (Resolution Switching)</h1>

  <figure>
    <img
        src="images/graz-uhrturm.jpg"
        srcset="
        images/graz-uhrturm-480.jpg 480w,
        images/graz-uhrturm-800.jpg 800w,
        images/graz-uhrturm-1200.jpg 1200w
        "
        sizes="
        (max-width: 40rem) 25vw,
        (max-width: 60rem) 75vw,
        100vw
        "
        alt="The clock tower overlooking the city of Graz.">

    <figcaption>
      This example uses the <code>srcset</code> and
      <code>sizes</code> attributes for resolution switching.
    </figcaption>
  </figure>
</section>
```




## 6. Interactive Content


Because Rslidy runs in the browser, it can execute JavaScript at runtime.
This enables integrations such as syntax highlighting, interactive
graphics, or live code. Be aware that dynamic content may not render
well in slide thumbnails and may require special handling for printing.

Source Code Highlighting using [Prism.js](https://prismjs.com/):

```html
<head>
<link rel="stylesheet" href="rslidy.min.css"/>
<script type="module" src="rslidy.min.js"></script>

<!-- Prism.js -->
<link rel="stylesheet" href="prism/prism.css"/>
<script src="prism/prism.js"></script>
</head>

<body>
<section>
<h1>Source Code Highlighting</h1>

<pre>
  <code class="language-html">
    <section>
      <h1>Hello</h1>
    </section>
  </code>
</pre>
</section>
</body>
```
For this Prism.js integration to work, the slide deck must include the
Prism assets (for example as `prism/prism.css` and `prism/prism.js`)
relative to the HTML file. The `<code>` elements must declare a language
class such as language-html, language-javascript, or language-css.
If additional languages or plugins are required, the corresponding Prism
components must be included as well.





Including live JS code using [D3-Hypertree](https://github.com/glouwa/d3-hypertree):
```html
<script src="hypertree/d3-hypertree.js"></script>

<link rel="stylesheet" href="hypertree/d3-hypertree-light.css"/>
<link rel="stylesheet" href="hypertree/d3-hypertree-config.css"/>


<section>
<h1>Including Live Code for Interactive Content</h1>
<div id="tree"></div>
</section>
<script>
document.addEventListener('DOMContentLoaded', function() {
const ht = new hyt.Hypertree(
{
parent: document.querySelector('#tree')
},
{
dataloader: hyt.loaders.fromFile('hypertree/products.d3.json'),
langInitBFS: (ht, n) => n.precalc.label = n.data.name,

layout: {
rootWedge: {
angle: 6.283184,
}
},

filter: {
maxlabels: 55
},

geometry: {
layerOptions: {
'stem-arc': {
invisible: true,
hideOnDrag: true,
},
'center-node': {
invisible: true,
hideOnDrag: true,
},
'labels-force':
{
invisible: true,
hideOnDrag: true,
},
'labels':
{
invisible: false,
hideOnDrag: false,
}

},
},

interaction: {
λbounds: [.3, .84],
onNodeClick: (n, m, l) => {
ht.api.goto({ re: -n.layout.z.re, im: -n.layout.z.im }, null)
.then(() => ht.drawDetailFrame())
}
}
}
)

ht.initPromise
.then(() => new Promise((ok, err) => ht.animateUp(ok, err)))
.then(() => ht.drawDetailFrame())
.then(() => {
document.documentElement.classList.add('rslidy-ready');
});
});
</script>
```

For the Hypertree to work, the assets must be available locally at the 
referenced paths.
The JSON data file must also be reachable at
`hypertree/products.d3.json`.

The slide deck has to be served over HTTP(S) (not opened via file://),
because the data loader needs to fetch the JSON file.




## 7. Responsive Tables

Use the `rslidy-responsive-table` class to create responsive, sortable
tables that adapt to any screen size. Sorting is provided only for
tables that use this class. On wide screens, tables are sorted via
clickable column headers, while on narrow screens a mobile sorting
heading with a column selector and direction buttons is shown. The
active sort column and direction are shared between desktop and mobile
interfaces. Sorting can be disabled explicitly by adding the
`rslidy-disable-sorting` class to the table element.

For improved readability, combine `rslidy-responsive-table` with
`rslidy-responsive-table-text-scaling` for automatic font-size scaling
and with the `rslidy-zebra` class for alternating row colours. The
`rslidy-text` class left-aligns textual content, while
`rslidy-numeric` right-aligns numeric values for easier comparison.
These alignment classes only need to be applied to the header cells. 
The corresponding table body cells automatically inherit
the alignment behaviour.

On narrow viewports, tables switch to a stacked layout. 
If table headers are declared using `scope="col"`, Rslidy atomatically 
derives and injects the corresponding `data-label` attributes for each 
table cell, ensuring that table content remains clearly labelled on 
mobile devices. Header cells should only be used with `scope="col"`. 
If no column scope is specified, table content is treated as 
numeric by default.


```html
<section>
  <h1>Responsive Table</h1>

  <table class="rslidy-responsive-table rslidy-responsive-table-text-scaling">
    <thead>
      <tr>
        <th scope="col" class="rslidy-text">Name</th>
        <th scope="col" class="rslidy-numeric">Value</th>
        <th scope="col" class="rslidy-text">Date</th>
      </tr>
    </thead>

    <tbody>
      <tr>
        <td>Example A</td>
        <td>42</td>
        <td>2026-01-05</td>
      </tr>
    </tbody>
  </table>
</section>
```

#### 7.1 Responsive Table Classes

Rslidy provides the following classes for configuring responsive
tables and formatting their content.

| Class | Purpose |
|-------|---------|
| `rslidy-responsive-table` | Enables responsive table behaviour. |
| `rslidy-responsive-table-text-scaling` | Enables automatic table text scaling. |
| `rslidy-disable-sorting` | Disables sorting for the entire table. |
| `rslidy-zebra` | Applies alternating row colours. |
| `rslidy-text` | Left-aligns textual content. |
| `rslidy-numeric` | Right-aligns numeric content. |
| `rslidy-date` | Formats date cells. |
| `rslidy-symbol` | Centres symbolic content. |


## 8. Helper Classes

Rslidy provides optional helper classes for common slide authoring
patterns. These classes can be used to create recurring layouts and
format content without writing custom CSS for each slide.

For practical examples of combining these classes, see the
[Rslidy Layouts Guide](README-layouts.md).



### 8.1 Slide Layouts

| Class | Element | Purpose |
|-------|---------|---------|
| `rslidy-titleslide` | `section`, `div.slide` | Centres title-slide content and enlarges headings. |
| `rslidy-sectionslide` | `section`, `div.slide` | Centres a section heading vertically and horizontally. |
| `rslidy-columns-even` | `div` | Arranges content in evenly distributed responsive columns. |
| `rslidy-column` | `div` | Contains vertically stacked column content and constrains its width. |
| `rslidy-grid` | `div` | Creates an automatically fitting grid layout. |
| `rslidy-item-half` | `div` | Creates an item with 50% width and padding. |
| `rslidy-item-auto` | `div` | Creates an item with automatic width and padding. |



### 8.2 Images and Videos

| Class | Element | Purpose |
|-------|---------|---------|
| `rslidy-images` | `div` | Centres media elements with a maximum height of 15em. |
| `rslidy-tall-images` | `div` | Centres larger media elements with a maximum height of 22em. |
| `rslidy-svg` | `img` | Constrains SVG image dimensions while preserving their aspect ratio. |
| `rslidy-no-dark-invert` | `img` | Prevents automatic SVG colour inversion in dark mode. |
| `disable-image-viewer` | `img` | Disables the image viewer for an individual image. |



### 8.3 Figures and Captions

| Class | Element | Purpose |
|-------|---------|---------|
| `rslidy-figure-left` | `figure` | Aligns a figure to the left edge of the slide. |
| `rslidy-center` | `figcaption` | Centres a figure caption. |
| `rslidy-fig-label` | `span` | Formats a figure label within a caption. |
| `rslidy-credit` | `span` | Formats attribution text within a figure caption. |



### 8.4 Text and Content Formatting

| Class | Element | Purpose |
|-------|---------|---------|
| `rslidy-description` | `div` | Adds a light-grey background to a description. |
| `rslidy-frame` | Any | Adds a thin border that adapts to the colour scheme. |
| `rslidy-note` | `p` | Displays smaller note text enclosed in brackets. |
| `rslidy-block` | `code` | Displays a code fragment as a separate inline block. |
| `rslidy-textpassage` | `div` | Indents subsequent paragraphs within a text passage. |
| `rslidy-li-intro` | `span` | Formats introductory text in a list item in italics. |
| `rslidy-isbn` | `span` | Automatically prepends an ISBN label. |



### 8.5 Lists

| Class | Element | Purpose |
|-------|---------|---------|
| `rslidy-incremental` | `ul` | Reveals list items incrementally during slide navigation. |
| `rslidy-compact` | `ul`, `ol` | Reduces spacing between list items. |



### 8.6 Footers, Credits and Licensing

| Class | Element | Purpose |
|-------|---------|---------|
| `rslidy-footer` | `div`, `p` | Places small footer text towards the bottom-right of a slide. |
| `rslidy-licence` | `div` | Centres compact licence text, typically on a title slide. |
| `rslidy-credits` | `div` | Displays a centred block of attribution text. |

The ID `rslidy-location` can be applied to a `div` element to
display location information.



### 8.7 Responsive Tables

Rslidy provides additional classes for responsive tables, including
sorting, text scaling, row colouring, and cell alignment.

See [Responsive Tables](#7-responsive-tables) for the complete
reference and usage examples.



### 8.8 Internal Classes

Rslidy automatically generates additional classes and identifiers
for slide navigation, toolbars, settings, animations, slide
numbering, and other internal components.

These internal classes are not intended to be applied manually by
slide creators and may change between Rslidy versions.



## 9. Themes and Colour Schemes

Rslidy supports themes via additional CSS files. Themes are applied by
including the theme stylesheet after `rslidy.min.css`, allowing it to
override the default styles. Example themes are provided in the
`build/library/themes/` directory.

```html
<link rel="stylesheet" href="rslidy.min.css"/>
<link rel="stylesheet" href="themes/tu-graz/theme.css"/>
<script type="module" src="rslidy.min.js"></script>

```html
<link rel="stylesheet" href="rslidy.min.css"/>
<link rel="stylesheet" href="themes/tu-graz/theme.css"/>
<script type="module" src="rslidy.min.js"></script>
```





## 10. Global Settings

Rslidy exposes configuration through `window.rslidy`. These settings can
be overridden in the `<head>` before the deck is shown. Global settings
offer a way of tweaking Rslidy’s internal behaviour.

```html
<head>
  <link rel="stylesheet" href="rslidy.min.css"/>
  <script type="module" src="rslidy.min.js"></script>
  
  <script>
    window.rslidy.close_menu_on_selection = true;
    window.rslidy.close_navigation_on_selection = true;
    window.rslidy.start_with_status_bar_minimized = true;
    window.rslidy.image_viewer = false;
    window.rslidy.block_slide_text_selection = true;
    window.rslidy.show_slide_dividers = false;
  </script>
</head>
```
These are the available settings:

- `image_viewer`:  
  If set to `false`, disables the image viewer component.  
  The default value is `true`.

- `close_menu_on_selection`:  
  If set to `true`, menus are closed automatically after a menu item has
  been selected.  
  The default value is `false`.

- `close_menu_on_unfocus`:  
  If set to `true`, menus are closed when they lose focus.  
  The default value is `true`.

- `close_navigation_on_selection`:  
  If set to `true`, the Slide Overview Panel and the Table of Contents
  Panel are closed after a slide has been selected.  
  The default value is `false`.

- `show_slide_dividers`:  
  If set to `true`, visual dividers between slides are shown in the
  progress bar.  
  The default value is `true`.


- `start_with_toolbar_minimized`:  
  If set to `true`, Rslidy starts with the toolbar minimised.  
  The default value is `false`.

---

## 11. Advanced Global Settings
Advanced global settings allow direct adjustment of internal variables
that affect scaling, interaction thresholds, and gesture handling. They
must also be overridden using JavaScript. These are the settings:

- `custom_aspect_ratio`:  
  Sets the aspect ratio for slide thumbnails. The default is `4:3`.  
  A value of `0` enables automatic calculation, which may cause scaling
  issues. Values greater than zero use `custom_width` for scaling.

- `overview_slide_zoom`:  
  Sets a zoom factor for slide thumbnails in the Slide Overview Panel.
  A value of `1` disables zooming.

- `doubletap_delay`:  
  Maximum delay between taps for a double-tap gesture, in milliseconds.
  The default value is `200`.

- `min_slide_font`:  
  Minimum font size allowed by the internal font scaling mechanism.
  The default value is `0.1em`.

- `max_slide_font`:  
  Maximum font size allowed by the internal font scaling mechanism.
  The default value is `5em`.

- `font_step`:  
  Step size used by the internal font scaling mechanism.
  The default value is `0.1em`.

- `swipe_max_duration`:  
  Maximum duration of a swipe gesture in milliseconds.
  The default value is `400`.

- `swipe_threshold`:  
  Minimum swipe distance, in `rem`, required to trigger a swipe.
  The default value is `3.75rem`.

- `swipe_y_limiter`:  
  Ratio between horizontal and vertical swipe distance required for a
  gesture to count as a swipe. The default value is `1`.

- `shake_sensitivity`:  
  Sensitivity of the shake gesture detection.
  The default value is `0.8`.

- `required_shakes`:  
  Number of consecutive shakes required to trigger the shake gesture.
  The default value is `4`.

- `print_frame`:  
  CSS definition of the slide frame used when printing.
  The default value is `0.05rem solid black`.

  

## 12. Responsive Content

Rslidy provides the responsive infrastructure for slide decks,
including viewport handling, scalable layout patterns, and responsive
user interface components. However, the slide creator remains
responsible for ensuring that the actual slide content is authored in a
responsive manner.

This includes using standard responsive HTML patterns where appropriate,
for example with the `<picture>` element or the `srcset` and `sizes`
attributes for responsive images. Rslidy also provides classes with
additional responsive behaviour, such as
`rslidy-responsive-table`, `rslidy-images`, and
`rslidy-tall-images`.

The helper classes `rslidy-images` and `rslidy-tall-images` are
optional layout utilities for arranging and centring media elements
within responsive flex containers.

They constrain the height of images and videos while preserving
their aspect ratios. They are not required for responsive images
in general.

### 12.1 Container Queries

Container queries allow styles to react to the available size of a
specific container instead of the size of the browser viewport.

Each `.slide` element in Rslidy is defined as a named CSS container:

```css
.slide {
  container-name: rslidy-slide;
  container-type: inline-size;
}
```

The value `inline-size` enables queries based on the horizontal width of
the slide. The name `rslidy-slide` allows slide creators to target this
container explicitly using `@container`.

Container query rules apply to elements inside the `.slide` container.
They do not directly style the `.slide` element itself.

For example, the following slide contains text and an image in a
two-column layout:

```html
<section>
<h1>Container Query Example</h1>

<div class="example-content">
  <div>
    <h2>Responsive Layout</h2>
    <p>
      This text is displayed next to the image when sufficient slide
      width is available.
    </p>
  </div>

  <figure>
    <img src="images/example.png"
         alt="Example responsive slide content"/>
    <figcaption>Example image.</figcaption>
  </figure>
</div>
</section>
```

The corresponding custom CSS initially defines two columns:

```css
.example-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
  align-items: center;
}
```

A container query can change the layout when the slide becomes narrower
than `40rem`:

```css
@container rslidy-slide (max-width: 40rem) {
  .example-content {
    grid-template-columns: 30rem;  
  }
}
```

The query searches for the nearest ancestor container named
`rslidy-slide`. In Rslidy, this is the surrounding `.slide` element.

When the available slide width is greater than `40rem`, the text and
image are displayed next to each other. When the slide width is
`40rem` or less, they are stacked vertically.

Container queries are particularly useful when slides are displayed in
different contexts, such as normal presentation mode, slide overview,
embedded slide decks, split-screen windows, or print layouts.

Slide creators should avoid custom CSS rules that override Rslidy's
responsive behaviour and should verify that layouts remain usable at
different slide widths.

An overview of layout options for creating slide decks in Rslidy is
provided in the
[Rslidy Layouts](README-layouts.md) guide.

