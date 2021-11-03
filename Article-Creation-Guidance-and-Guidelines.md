This outlines the creation process and standards for Kamino articles.

# YAML Header

The header includes parameters needed to render the HTML output to the website standard, including CSS styling and HTML fragments for enabling google analytics, header, and footer.

```
pagetitle: "World Electricity Production"<br/><br/>
output:<br/><br/>
  html_document:<br/><br/>
    theme: lumen<br/><br/>
    css: "../../../z-assemblers/assets/styles/content.css"<br/><br/>
    df_print: paged<br/><br/>
    mathjax: NULL<br/><br/>
    code_folding: show<br/><br/>
    include:<br/><br/>
      in_header: ["../../../z-assemblers/fragments/google-analytics.html", "../../../z-assemblers/fragments/header.html"]<br/><br/>
      after_body: "../../../z-assemblers/fragments/footer.html"<br/><br/>
    self_contained: false<br/><br/>
    lib_dir: "vendor"<br/><br/>
```

# Set-up Chunk

```
knitr::opts_chunk$set(message=FALSE, warning=FALSE, echo=FALSE)
options(scipen = 999) ## To disable scientific notation

# Clear environment and memory
rm(list = ls(all.names = TRUE)) # will clear all objects including hidden objects.
gc() #free up memory and report the memory usage.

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
# Article Title (the thematic subject of content)
## Article SubTitle (the task and method)

...{r, out.width="60%", fig.align="center", fig.cap="Photo by XXX XXXX on Unsplash"}

masthead <- "assets/XXX-XXXX-unsplash.jpg"
knitr::include_graphics(masthead, dpi=72)

...

> The quote...\
--- Attribution\

***
```

# Article Content

Sections are declared with H3 and H4 tags.

```
### Section
#### SubSection
```

# Citing References

References are cited inline:

```
* Narrative and Data Source: Child Labor, Our World in Data, https://ourworldindata.org/child-labor
```

Or in bibtex format:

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