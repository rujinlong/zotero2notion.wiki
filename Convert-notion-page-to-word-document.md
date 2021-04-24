1. Export notion page as markdown format (ex. `draft.md`)
2. Export zotero library as bibtex format (ex. `bibtex.bib`)
3. Format `draft.md` to R markdown format (ex. `draft.Rmd`)
```sh
format_notion_article.py -i draft.md -r bibtex.bib -o draft.Rmd
```
4. Convert `draft.Rmd` to word format (ex. draft.docx)
```sh
Rscript -e "rmarkdown::render('draft.Rmd', 'word_document')"
```

Seleted references were saved to `draft.Rmd.bibtex`.