This section provides guidelines as well as tips & tricks to help your with the process of creating content for the umi documentation.

As stated bellow, we recommend you use [Atom](https://atom.io) as your text editor of choice since it handles well the Markdown syntax and allows to preview changes before committing to the repo. Furthermore, a nifty packages helps us handle images in a more consistent way. See [Handling Images](#handling-images) below.

## The document structure

The document structure (Table Of Content, TOC) is handled in part automatically and manually. To learn more about the specific structure of TOCs and how you can manage your own TOCs within the document you are preparing, visite [Sphinx: The Toc tree](http://www.sphinx-doc.org/en/stable/markup/toctree.html). ![The table of content](assets/Contribution-guidelines-b61c2f1b.png)

## Adding new content
All new pages or subjects must be put in the `docs/` folder inside a folder structure resembling the table of content structure. For example, if we want to add a new example-file to the Examples section, we would first create a new file inside `docs/examples` with the extension `.md` for Markdown.

What about the table of contents? If we take a look at the file named `_examples.rst` located at the root of the Examples folder, it contains a bit of code that generates a Table of Content (toctree). With the keyword `:glob:`, all entries are  matched against the list of available documents under the folder where the `.rst` file is located, and matches are inserted into the list alphabetically. ![](assets/Contribution-guidelines-07796933.png)
The name of the table of content item will be inherited from the title of each documents. The title of a document will be the line where the Markdown heading-1 tag is placed (eg.: `# This is a Title`)

## Formatting content
Formatting content is very easy using the Markdown syntax. Markdown has been designed to create rich html formats without writing complicated code. Markdown is just regular text with a few non-alphabetic characters thrown in, like `#` or `*`.

## Handling images
Most certainly, your documents will contain images. To maintain a certain consistency, we recommend you use [Atom](https://atom.io) in combination with the [*Markdown Image Assistant Package*](https://atom.io/packages/markdown-image-assistant). With Atom installed, head over to `Settings -> Install` and search for `markdown-image-assistant` by tlnagy. Click on install.

![How to install the image processor](assets/Contribution-guidelines-05a2d42a.gif)

Once you have installed the package, adding an image to your document is a matter of dragging and dropping. The syntax will be generated automatically and the image will be filed inside a folder named `assets`. The image's name will be changed to your document's title with a unique identifier. Consistency will be achieved!
