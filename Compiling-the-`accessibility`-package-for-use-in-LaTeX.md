# Where is the Accessibility Package?
The `source/accessibility.sty` style file provides the `accessibility` package that is used by LaTeX. This file can be found in `/source`.

Users are advised to download a version from CTAN or use the most recent release at https://github.com/AndyClifton/accessibility/releases.

# How is `accessibility.sty` generated?
`/source/accessibility.sty` is produced by running `/source/batch.tex` through latex to process `access.tex` and produce `accessibility.sty`.

If you look at `/source/batch.tex` you'll see that the `docstrip` utility is used:

```latex
\def\batchfile{batch.tex}
\input docstrip.tex
\generateFile{accessibility.sty}{f}{\from{access.tex}{package}}
```

To keep things simple(ish) I use symbolic links from the `samples` directories back to `source/accessibility.sty`. This allows me to have just one copy of the `accessibility.sty` file in this repository.

# Testing modifications to `accessibility.sty`
This is probably connected to a specific bug or feature request. I suggest creating a new directory in the samples folder for whatever branch / pull is being tested. You may want to use the branch or issue name for the directory so you don't go crazy, for example `article_supportFancyHeader` or `article_issue16`.

You can then hand-edit copies of `accessibility.sty` in that directory during the development process.

Once everything works, modify `access.tex` and run `batch.tex` to bring `source/accessibility.sty` up to date, and replace the local copy with a link to `source/accessibility.sty`.

This is a bit messy but I am not sure how else to do it.

