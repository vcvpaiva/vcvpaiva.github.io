What to upload to github.com/vcvpaiva/vcvpaiva.github.io
========================================================
Your site IS this repository: GitHub Pages serves it at vcvpaiva.github.io.
Committing these files publishes them.

AT THE TOP LEVEL (replacing what is there, except slides.html which is new):

    slides.html          NEW - chronological list of 168 talks
                         -> https://vcvpaiva.github.io/slides.html
    dePaiva.bib          263 entries (artemov1999workshop withdrawn)
    publications.html    regenerated to match
    pubs.html            links the slides page; count corrected to 263
    talks.html           now points at the full slides page

IN _layouts/ (replacing):

    default.html         adds "Slides" to the navigation bar, between
                         Publications and Recorded talks

AS A FOLDER:

    includes/talks/slideshare/     107 decks, 110 MB
                                   -> /includes/talks/slideshare/<name>.pdf

HOW, in the GitHub web interface:
  1. Open the repository, click "Add file" then "Upload files".
  2. Drag in the five top-level files.
  3. Drag in the "includes" folder and the "_layouts" folder - GitHub keeps
     the structure.
  4. Commit straight to master. The site rebuilds in a minute or two.

WHY THE LINKS WORK: slides.html refers to the decks as
/includes/talks/slideshare/<name>.pdf, which is where they land, and it has
no YAML front matter, so Jekyll copies it through untouched.

The decks were recompressed from 893 MB to 110 MB (images at 120 dpi);
largest is 8 MB, against GitHub's 100 MB per-file limit.
