This outlines the creation process and standards for Kamino articles.

# YAML Header

The header includes parameters needed to render the HTML output to the website standard, including CSS styling and HTML fragments for enabling google analytics, header, and footer.

```
pagetitle: "World Electricity Production"
output:
  html_document:
    theme: lumen
    css: "../../../z-assemblers/assets/styles/content.css"
    df_print: paged
    mathjax: NULL
    code_folding: show
    include:
      in_header: ["../../../z-assemblers/fragments/google-analytics.html", "../../../z-assemblers/fragments/header.html"]
      after_body: "../../../z-assemblers/fragments/footer.html"
    self_contained: false
    lib_dir: "vendor"
```

Important: take note of the title, entered as the name of the article.

# Set-up Chunk

```
knitr::opts_chunk$set(message=FALSE, warning=FALSE, echo=FALSE)
options(scipen = 999) ## To disable scientific notation

# Clear environment and memory
rm(list = ls(all.names = TRUE)) # will clear all objects including hidden objects.
gc() #free up memory and report the memory usage.

# Load needed libraries
library(x)
library(y)

```
And for cases with plots, we include the standard font:

```
library(showtext)
## Loading Google fonts (https://fonts.google.com/)
font_add_google("Inconsolata", "inconsolata")
# turn on showtext
showtext_auto()
```

# Module Tag

The module tag provides a basic "breadcrumb" for the content taxonomy.

```
<div class="activity">
INGEST  
</div>
```

# Front Matter

The front matter includes a title, subtitle, masthead image, quote, and horizontal line.

```
# Article Title (the thematic subject of the content)
## Article SubTitle (the task and method)

...{r, out.width="60%", fig.align="center", fig.cap="Photo by XXX XXXX on Unsplash"}

masthead <- "assets/XXX-XXXX-unsplash.jpg"
knitr::include_graphics(masthead, dpi=72)

...

> The quote...\
--- Attribution\

***
```

In addition to the figure caption, you can also add figure subtext.

```
<div class="figure-text">A smile from Pune, India</div>
```

# Article Content

## Sections

Sections are declared with H3 and H4 tags.

```
### Section
#### SubSection
```

## Figures (from data-driven visualizations)

All figures should be rendered via the library ggirafe.  In cases when it is not possible, the output should be svg.  Figure code blocks should be given a width of 100% -> out.width = "100%".  The girafe output should use a consistent aspect ratio of 16:9, 16:12, or 16:16, and be sized appropriately via the width parameter.

```
girafe(ggobj = v1, width_svg = 16, height_svg = 9,
      options = list(opts_sizing(rescale = TRUE, width = 0.8)))
```

## HTML tags styled by CSS

A few HTML tags have styling to provide additional options for representing text in articles.

A side note and <u>underline</u>:

```
<aside>
<p>A note of <u>reference</u> that is set in the side margin.</p>
</aside>
```

Highlighting text

```
<mark>highlighted text</mark>
```

Styling for inline code

```
<kbd>ggplot()</kbd>
```

There are also a few options for showing additional details.  Such as a tip block...

```
<details class="tip">
  <summary>✱ Tip</summary>
  a small but useful piece of practical advice.
</details>
```

a reminder...

```
<details class="reminder">
  <summary>⚑ Reminder</summary>
  a thing that causes someone to remember something.
</details>
```

...or a technical note

```
<details class="technical">
  <summary>⚙ Technical</summary>
  relating to a particular subject, art, or craft, or its techniques.
</details>
```

# Citing References

References are cited inline:

```
* Narrative sources: The Narrative Source, [GO](https://github.com/UN-AVT/kamino-source){target="_blank"}
* Data sources: The Data Source, [GO](https://github.com/UN-AVT/kamino-source){target="_blank"}
```

Or in BibTeX format:

```
<pre>
@misc{ortizospina_2013_child,
  author = {Ortiz-Ospina, Esteban and Roser, Max},
  title = {Child Labor},
  url = {https://ourworldindata.org/child-labor},
  urldate = {2021-02-24},
  year = {2013},
  organization = {Our World in Data}
}
</pre>
```

# Push to Production

When an article is ready for production, to be migrated to the web platform, this chunk is manually run.  It will move the HTML file and masthead image to the appropriate web directory.  It will then remove the HTML file and vendor folder from the source folder.

```
...{r, echo=FALSE, eval=FALSE, message=FALSE, warning=FALSE, class.source='fold-hide'}
# eval = FALSE as default; run manually as chunk
# PUSH TO PRODUCTION
source("../../../z-scripts/create_production_output.R", local = knitr::knit_global())
...
```

# Footer

A snippet of javascript code is needed for footer placement.

```
...{js, message=FALSE, warning=FALSE, echo=FALSE}

// Must be included to position footer
$(function() {
  $('.main-container').after($('.footer'));
})
...
```