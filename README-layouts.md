
# Rslidy Layouts Guide

This guide demonstrates the main layout options available in
Rslidy, based on provided templates. It covers a title slide,
simple slide layouts and multi-column layouts.



## 1. Title Slide

Use the `rslidy-titleslide` class for an opening slide.
You can also add a licence using a `<div>` with the
`rslidy-licence` class.

```html
<section class="rslidy-titleslide">
  <h1>Rslidy Layouts</h1>
  <h2>Title Slide</h2>
  <h3>Graz University of Technology, Austria</h3>

  <div id="rslidy-location">
    <p>Graz, Austria</p>
  </div>

  <div class="rslidy-licence">
    <p>
      © Copyright 2026 by the author(s).
    </p>
  </div>
</section>
```
<img src="src/tests/images/layouts/rslidy-title-slide.png" alt="Figure1" style="border:0.1em solid;">

[Rslidy Layout Example](https://tugraz-isds.github.io/rslidy/layouts/index.html)






## 2. Section Slide

Use the `rslidy-sectionslide` class to create a centred section
divider slide separating chapters or sections of a presentation.

```html
<section class="rslidy-sectionslide">
  <h1>Example Section Slide</h1>
</section>
```
<img src="src/tests/images/layouts/rslidy-section-slide-example.png" alt="Figure1" style="border:0.1em solid;">

[Rslidy Layout Example](https://tugraz-isds.github.io/rslidy/layouts/index.html#2)






## 3. Simple Slide Layouts with Content Elements

Basic layouts for slides featuring text, bullet points, images, 
videos, or responsive tables in a clear single-column design.



### 3.1 Single Bullet Points
Simple slide with an unordered bullet list.

```html
<section>
  <h1>Single Bullet Points</h1>
  <ul>
    <li>Bullet Point 1</li>
    <li>Bullet Point 2</li>
    <li>Bullet Point 3</li>
    <li>Bullet Point 4</li>
    <li>Bullet Point 5</li>
  </ul>
</section>
```
<img src="src/tests/images/layouts/rslidy-single-bullet-points.png" alt="Figure1" style="border:0.1em solid;">

[Rslidy Layout Example](https://tugraz-isds.github.io/rslidy/layouts/index.html#3)






### 3.2 Single Image
Images can be included using the standard HTML `<img>` element.
The optional `rslidy-images` and `rslidy-tall-images` classes
provide responsive layouts for images and videos.
The `rslidy-images` class constrains media elements to a maximum
height of 15em, while `rslidy-tall-images` provides a maximum
height of 22em.
The image viewer is automatically associated with images unless
explicitly disabled using the `disable-image-viewer` class.
```html
<section>
  <h1>Single Image</h1>
  <figure>
    <div class="rslidy-tall-images">
      <img src="images/image_viewer_example_slide.png"
           alt="Rslidy Image Viewer"/>
    </div>
    <figcaption>
      <span class="rslidy-fig-label">Figure 1</span>:
      The image viewer is automatically attached to the image.
      Pan and zoom via mouse, keyboard, or on-screen controls.
    </figcaption>
  </figure>
</section>
```
<img src="src/tests/images/layouts/rslidy-single-image.png" alt="Figure1" style="border:0.1em solid;">

[Rslidy Layout Example](https://tugraz-isds.github.io/rslidy/layouts/index.html#4)





### 3.3 Responsive Image (Art Direction)
Use the `<picture>` element to display different image crops for 
varying screen sizes. This enables art direction by showing a 
narrow crop on phones, a medium crop on tablets, and a wide crop 
on desktop screens.
```html
<section>
<h1>Responsive Image (Art Direction)</h1>

<figure>
<div class="rslidy-tall-images">
<picture>
<!-- Narrow crop for narrow widths -->
<source media="(max-width: 40rem)"
        srcset="images/graz-uhrturm-narrow.jpg">
<!-- Medium crop for medium widths -->
<source media="(max-width: 80rem)" srcset="images/graz-uhrturm-medium.jpg">
<!-- Original wide image -->
<img src="images/graz-uhrturm.jpg"
     alt="Photo of Graz Clock Tower, in three diffeent crop widths.">
</picture>
</div>
<figcaption>
This slide demonstrates responsive images using the <code>&lt;picture&gt;</code> element.
Depending on screen width, a different crop of the same image is loaded.
<br/><span class="rslidy-credit">Image from
<a href="https://pixabay.com/photos/graz-austria-styria-clock-tower-1638892/">Pixabay,</a>
used under the terms of the
Pixabay <a href="https://pixabay.com/service/license-summary/">licence.</a>
</span>
</figcaption>
</figure>
</section>
```
<img src="src/tests/images/layouts/rslidy-responsive-image-art-direction.png" alt="Figure1" style="border:0.1em solid;">

[Rslidy Layout Example](https://tugraz-isds.github.io/rslidy/layouts/index.html#5)





### 3.4 Responsive Image (Resolution Switching)
Use the `srcset` and `sizes` attributes on an `<img>` element to let the
browser choose the most suitable image based on viewport width and display
density. The srcset list defines image files with intrinsic widths (e.g.
320w, 640w, 1280w), while sizes describes how large the image appears
under different conditions. The browser selects the optimal file.
```html
<section>
<h1>Responsive Image (Resolution Switching)</h1>

<figure>
<div class="rslidy-tall-images">
  <img
    src="images/graz-uhrturm.jpg"
    srcset="
    images/graz-uhrturm-480.jpg 480w,
    images/graz-uhrturm-800.jpg 800w,
    images/graz-uhrturm-1200.jpg 1200w
    "
    sizes="(max-width: 40rem) 25vw,
    (max-width: 60rem) 75vw,
    100vw"
    alt="The clock tower overlooking the city of Graz, Austria">
</div>
<figcaption>
  This slide demonstrates responsive images using the
  <code>srcset</code> and <code>sizes</code> attributes on
  an <code>&lt;img&gt;</code> element. The image is fetched at
  the appropriate resolution for the device.
  <br/><span class="rslidy-credit">Image from
<a href="https://pixabay.com/photos/graz-austria-styria-clock-tower-1638892/">Pixabay,</a>
used under the terms of the
Pixabay <a href="https://pixabay.com/service/license-summary/">licence.</a>
</span>
</figcaption>
</figure>
</section>
```

<img src="src/tests/images/layouts/rslidy-responsive-image-resolution-switching.png" alt="Figure1" style="border:0.1em solid;">

[Rslidy Layout Example](https://tugraz-isds.github.io/rslidy/layouts/index.html#6)



### 3.5 Single Video

Embed a video using the same structure as image slides.
When wrapped in .rslidy-images or .rslidy-tall-images, videos scale 
responsively while maintaining their aspect ratio.

```html
<section>
  <h2>Single Video</h2>
  <figure>
    <div class="rslidy-tall-images">
      <video controls autoplay muted loop poster="images/skiing-thumbnail.jpg">
        <source src="images/skiing.mp4" type="video/mp4"/>
        <img src="images/skiing-thumbnail.jpg"
             alt="Skiing Video." />
      </video>
    </div>
    <figcaption>
      Short skiing video with sound.
      <br/>
      <span class="rslidy-credit">Video used from
    <a href="https://www.pexels.com/video/ski-montagne-skier-piste-de-ski-4274798/">Pexels,</a>
    under the terms of the Pexels <a href="https://www.pexels.com/license/">license.</a>
    </span>
    </figcaption>
  </figure>
</section>
```
<img src="src/tests/images/layouts/rslidy-single-video.png" alt="Figure1" style="border:0.1em solid;">

[Rslidy Layout Example](https://tugraz-isds.github.io/rslidy/layouts/index.html#7)




### 3.6 Responsive Table
Use the `rslidy-responsive-table` class to create a responsive, 
sortable table that adapts to any screen size. Combine it with
`rslidy-responsive-table-text-scaling` for automatic font size 
scaling, or the class `rslidy-zebra` for 
alternating row colours. The `rslidy-text` class left-aligns text 
content, while `rslidy-numeric` right-aligns numbers for easier 
comparison.
This responsive table also adds header labels 
as data-label attributes to each cell, ensuring that table data 
remains clearly labelled in the mobile stacked layout.

For the complete reference of responsive table classes, including
text scaling, sorting configuration, row colouring, and cell
alignment, see
[Responsive Tables](README-slide-creator-guide.md#7-responsive-tables).
```html
<section>
  <h1>Responsive Table with Sorting: Smartphone Features Comparison
    (2025)</h1>
  <table class="rslidy-responsive-table rslidy-responsive-table-text-scaling">
    <thead>
    <tr>
      <th scope="col" class="rslidy-text">Smartphone</th>
      <th scope="col" class="rslidy-text">Operating System</th>
      <th scope="col" class="rslidy-numeric">Battery (mAh)</th>
      <th scope="col" class="rslidy-numeric">Display Size (″)</th>
      <th scope="col" class="rslidy-numeric">Storage (GB)</th>
      <th scope="col" class="rslidy-numeric">Price ($)</th>
      <th scope="col" class="rslidy-text">Release Date</th>
    </tr>
    </thead>
    <tbody>
    <tr>
      <td class="rslidy-text">Samsung Galaxy</td>
      <td class="rslidy-text">Android</td>
      <td class="rslidy-numeric">5000</td>
      <td class="rslidy-numeric">6.8</td>
      <td class="rslidy-numeric">512</td>
      <td class="rslidy-numeric">1199</td>
      <td class="rslidy-text">2025-03-15</td>
    </tr>
    <tr>
      <td class="rslidy-text">iPhone</td>
      <td class="rslidy-text">iOS</td>
      <td class="rslidy-numeric">4500</td>
      <td class="rslidy-numeric">6.7</td>
      <td class="rslidy-numeric">512</td>
      <td class="rslidy-numeric">1399</td>
      <td class="rslidy-text">2025-09-22</td>
    </tr>
    <tr>
      <td class="rslidy-text">Xiaomi</td>
      <td class="rslidy-text">Android</td>
      <td class="rslidy-numeric">4800</td>
      <td class="rslidy-numeric">6.7</td>
      <td class="rslidy-numeric">256</td>
      <td class="rslidy-numeric">899</td>
      <td class="rslidy-text">2025-02-28</td>
    </tr>
    <tr>
      <td class="rslidy-text">Oppo Find</td>
      <td class="rslidy-text">Android</td>
      <td class="rslidy-numeric">4600</td>
      <td class="rslidy-numeric">6.7</td>
      <td class="rslidy-numeric">256</td>
      <td class="rslidy-numeric">999</td>
      <td class="rslidy-text">2025-05-10</td>
    </tr>
    <tr>
      <td class="rslidy-text">Vivo</td>
      <td class="rslidy-text">Android</td>
      <td class="rslidy-numeric">4700</td>
      <td class="rslidy-numeric">6.8</td>
      <td class="rslidy-numeric">512</td>
      <td class="rslidy-numeric">849</td>
      <td class="rslidy-text">2025-07-05</td>
    </tr>
    <tr>
      <td class="rslidy-text">Realme</td>
      <td class="rslidy-text">Android</td>
      <td class="rslidy-numeric">4500</td>
      <td class="rslidy-numeric">6.7</td>
      <td class="rslidy-numeric">256</td>
      <td class="rslidy-numeric">749</td>
      <td class="rslidy-text">2025-04-18</td>
    </tr>
    <tr>
      <td class="rslidy-text">Huawei</td>
      <td class="rslidy-text">HarmonyOS</td>
      <td class="rslidy-numeric">5000</td>
      <td class="rslidy-numeric">6.8</td>
      <td class="rslidy-numeric">512</td>
      <td class="rslidy-numeric">1099</td>
      <td class="rslidy-text">2025-06-01</td>
    </tr>
    <tr>
      <td class="rslidy-text">Motorola</td>
      <td class="rslidy-text">Android</td>
      <td class="rslidy-numeric">4400</td>
      <td class="rslidy-numeric">6.5</td>
      <td class="rslidy-numeric">256</td>
      <td class="rslidy-numeric">699</td>
      <td class="rslidy-text">2025-08-12</td>
    </tr>
    <tr>
      <td class="rslidy-text">Google Pixel</td>
      <td class="rslidy-text">Android</td>
      <td class="rslidy-numeric">4350</td>
      <td class="rslidy-numeric">6.4</td>
      <td class="rslidy-numeric">256</td>
      <td class="rslidy-numeric">799</td>
      <td class="rslidy-text">2025-01-30</td>
    </tr>
    </tbody>
  </table>
</section>
```
<img src="src/tests/images/layouts/rslidy-responsive-table.png" alt="Figure1" style="border:0.1em solid;">

[Rslidy Layout Example](https://tugraz-isds.github.io/rslidy/layouts/index.html#8)



## 4. Multi-Column Layouts

Layouts that split slides into multiple columns for balanced 
side-by-side content.
Use the `rslidy-columns-even` class to create equally wide columns 
for parallel content.
The `rslidy-column` then defines a column with basic CSS styling.



### 4.1 Two-Columns Bullet Points (Incremental)

Divide the slide into two evenly sized columns with bullet points on 
both sides.
By applying the `rslidy-incremental` class to each `<ul>` element, the
bullet points appear incrementally in response to user input during the
presentation (e.g. pressing the arrow keys or space bar).

```html
<section>
  <h1>Two Column: Bullet Points (Incremental)</h1>
  <div class="rslidy-columns-even">
    <div class="rslidy-column">
      <ul class="rslidy-incremental">
        <li>Left Bullet Point 1</li>
        <li>Left Bullet Point 2</li>
        <li>Left Bullet Point 3</li>
        <li>Left Bullet Point 4</li>
        <li>Left Bullet Point 5</li>
      </ul>
    </div>
    <div class="rslidy-column">
      <ul class="rslidy-incremental">
        <li>Right Bullet Point 1</li>
        <li>Right Bullet Point 2</li>
        <li>Right Bullet Point 3</li>
        <li>Right Bullet Point 4</li>
        <li>Right Bullet Point 5</li>
      </ul>
    </div>
  </div>
</section>
```
<img src="src/tests/images/layouts/rslidy-two-columns-bullets.png" alt="Figure1" style="border:0.1em solid;">

[Rslidy Layout Example](https://tugraz-isds.github.io/rslidy/layouts/index.html#10)



### 4.2 Bullet Points Left – Image Right

Combine Bullet Points on the left with an image on the right.

```html
<section>
  <h1>Two Column: Bullets Left - Image Right</h1>
  <div class="rslidy-columns-even">
    <div class="rslidy-column">
      <ul>
        <li>Bullet Point 1</li>
        <li>Bullet Point 2</li>
        <li>Bullet Point 3</li>
        <li>Bullet Point 4</li>
        <li>Bullet Point 5</li>
      </ul>
    </div>
    <div class="rslidy-column">
      <figure>
        <div class="rslidy-images">
          <img src="images/rslidy_example_slide.png"
               alt="example slide Rslidy: Example Slide"/>
        </div>
        <figcaption>Rslidy: Example slide.</figcaption>
      </figure>
    </div>
  </div>
</section>
```
<img src="src/tests/images/layouts/rslidy-bullets-left-image-right.png" alt="Figure1" style="border:0.1em solid;">

[Rslidy Layout Example](https://tugraz-isds.github.io/rslidy/layouts/index.html#11)





### 4.3 Two Column: Two images

Display images side-by-side.

```html
<section>
  <h1>Two Image Layout</h1>
  <div class="rslidy-columns-even">
    <div class="rslidy-column">
      <figure>
        <div class="rslidy-images">
          <img src="images/rslidy_example_slide.png"
               alt="Example Slide"/>
        </div>
        <figcaption>Rslidy: Example slide.</figcaption>
      </figure>
    </div>
    <div class="rslidy-column">
      <figure>
        <div class="rslidy-images">
          <img src="images/rslidy_example_slide.png"
               alt="Example Slide"/>
        </div>
        <figcaption>Rslidy: Example slide 2.</figcaption>
      </figure>
    </div>
  </div>
</section>
```
<img src="src/tests/images/layouts/rslidy-two-images.png" alt="Figure1" style="border:0.1em solid;">

[Rslidy Layout Example](https://tugraz-isds.github.io/rslidy/layouts/index.html#12)






### 4.4 Two Column: One Image, One Video

Example with an image on the left and a video on the right.

```html
<section>
  <h1>One Image, One Video</h1>
  <div class="rslidy-columns-even">
    <div class="rslidy-column">
      <figure>
        <div class="">
          <img src="images/rslidy_example_slide.png"
               alt="Example Slide"/>
        </div>
        <figcaption>Rslidy: Example slide.</figcaption>
      </figure>
    </div>
    <div class="rslidy-column">
      <figure>
        <div class="">
          <video controls autoplay muted loop
                 poster="images/all-slides.gif">
            <source src="images/image-viewer.mp4"
                    type="video/mp4"/>
            <img src="images/image-viewer.gif"
                 alt="Preview animation"/>
          </video>
        </div>
        <figcaption>
          Showing the image viewer as an mp4 video.<br/>
          <span class="rslidy-credit">Screen capture taken from
          Rslidy.</span>
        </figcaption>
      </figure>
    </div>
  </div>
</section>
```
<img src="src/tests/images/layouts/rslidy-one-image-one-video.png" alt="Figure1" style="border:0.1em solid;">


[Rslidy Layout Example](https://tugraz-isds.github.io/rslidy/layouts/index.html#13)



## 5. Themes
Rslidy supports themes that define the visual appearance of
slides, including background-colours, typography, and background images.
Each theme is implemented as a CSS file located in the `themes`
folder. You can apply a theme by importing its CSS file into the`<head>` 
section of your HTML document:

```html
<head>
  <meta charset="UTF-8"/>
  <!-- for css3 media queries to work properly on mobile devices-->
  <meta name="viewport" content="width=device-width, initial-scale=1"/>
  
  <title>Layouts</title>
  
  <link rel="stylesheet" href="rslidy.min.css"/>
  <script type="module" src="rslidy.min.js"></script>
  <!-- for custom css sheets-->
  <link rel="stylesheet" href=".themes/tu-graz/theme.css"/>
</head>
```