# AI-generated results

## Local preview

On macOS, double-click `preview.command` in Finder. Alternatively, run `python3 preview.command` in this directory. The launcher uses Python 3 to start a server on a free port on your computer and opens the page in your browser. Refresh after edits. Press Control-C in the terminal to stop the server.

You can also open [index.html](index.html) directly in a browser without a server or build step.

## Add a paper

1. Place the PDF and any supporting files in [files/](files/). Use short filenames without spaces, such as `paper-slug.pdf`.
2. In [index.html](index.html), copy the block from `<article id="paper-slug">` through `</article>`. Paste it below `<!-- Add papers here, newest first. -->`, above any earlier entries.
3. Replace `paper-slug` throughout the new block with a unique name. The title and `[PDF]` both link to the PDF. Remove the `[TeX]` link if there is no source file, or add similar links for other files.
4. Fill in the title, date, abstract, and comments. The date is optional. If you keep it, use `YYYY-MM-DD` in the `datetime` attribute and a readable date between the tags.
5. Reload the page and check each link. The empty message disappears when the first article is present.

Keep the article ID stable so that links such as `#paper-slug` continue to work across revisions.
