# ruby-cheatsheet-ebook
## Guide to create an ePub

### Packaging the EPUB
To generate the final .epub; from inside the `ruby cheatsheet` directory. Run these two commands to generate the ebook.

- `zip -X0 cheatsheet.epub mimetype`
- `zip -Xr9 cheatsheet.epub META-INF OEBPS`

Run this command to test if the process was successful. This is optional.
- `epubcheck cheatsheet.epub`
