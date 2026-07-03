This page documents the manually maintained Obsidian, Pandoc, and MiKTeX configuration used with the [[Zettelkasten software inventory]]. The inventory page records installed software and repository files; this page records the working configuration used to create notes and export them to LaTeX or PDF.

## Configuration paths

| Item | Location |
|---|---|
| Zettelkasten vault | `C:\Users\fleng\Zettelkasten` |
| Enhancing Export settings | `C:\Users\fleng\Zettelkasten\.obsidian\plugins\obsidian-enhancing-export\data.json` |
| Export output directory | `C:\Users\fleng\Zettelkasten\LaTeX` |
| Bibliography JSON | `C:\Users\fleng\Zettelkasten\media\My Library.json` |
| Pandoc executable | `pandoc` |
| Pandoc LaTeX template | `C:\Users\fleng\mytexmf\tex\latex\templates\template.tex` |
| Local LaTeX color package | `C:\Users\fleng\mytexmf\tex\latex\mystylefiles\LatexColors.incl.sty` |
| Local TEXMF root | `C:\Users\fleng\mytexmf` |

The repository source files for this configuration are:

| Repository path | Purpose |
|---|---|
| [`templates/NewFileTemplate.md`](https://github.com/flengyel/Zettel/blob/main/templates/NewFileTemplate.md) | Obsidian Templater template for creating a new Zettel. |
| [`templates/Timestamp.md`](https://github.com/flengyel/Zettel/blob/main/templates/Timestamp.md) | Obsidian Templater template for inserting a bracketed timestamp. |
| [`templates/WikilinkTitle.md`](https://github.com/flengyel/Zettel/blob/main/templates/WikilinkTitle.md) | Obsidian Templater template for appending a linked note title after an ID-only WikiLink. |
| [`pandoc/template.tex`](https://github.com/flengyel/Zettel/blob/main/pandoc/template.tex) | Modified Pandoc LaTeX template used by LaTeX and PDF export. |
| [`LaTeX/LatexColors.incl.sty`](https://github.com/flengyel/Zettel/blob/main/LaTeX/LatexColors.incl.sty) | LaTeX color style file installed in the local TEXMF tree. |

## Obsidian Templater templates

### New file template

`templates/NewFileTemplate.md` creates a new Zettel. It prompts for an alpha keyword and a title, builds the note ID from the alpha keyword plus the current timestamp, renames the file to that ID, and writes the standard front matter and section skeleton:

```markdown
---
id: <ID>
title: <ID> <TITLE>
reference-section-title: References
---
# <TITLE>

## SEE ALSO

## References
```

This template implements the note-format relation used throughout the Zettelkasten: the filename is the immutable ID, the `id:` field is the same ID, the `title:` field begins with the ID followed by the title, and the H1 contains only the title.

### Timestamp template

`templates/Timestamp.md` inserts a timestamp of the form:

```markdown
[YYYY-MM-DD HH:mm:ss]
```

The timestamp template is mainly useful in periodic notes and working-log notes.

### WikiLink title template

`templates/WikilinkTitle.md` operates on the current editor line. It finds an ID-only WikiLink such as:

```markdown
[[CATS.1.0.24.0416]]
```

then opens the linked note, reads its `title:` field, strips the leading ID when it matches the WikiLink target, and inserts the remaining title as plain text after the WikiLink:

```markdown
[[CATS.1.0.24.0416]] Loose ends and co-loose coends
```

For `SEE ALSO` lines, use the portable index-link form:

```markdown
[[<ID>]]  <TITLE>  
```

The WikiLink target remains ID-only, the title remains plain text outside the WikiLink, two spaces follow the closing `]]`, and two trailing spaces request a Markdown hard line break in previewers that implement that rule.

## Export path

The export path is:

```text
Obsidian note -> Enhancing Export plugin -> Pandoc -> MiKTeX / pdflatex -> PDF or LaTeX output
```

The note supplies Markdown, Pandoc citations, image links, raw LaTeX or TikZ code blocks, and optional YAML metadata. Enhancing Export supplies the Pandoc command-line arguments. Pandoc reads the Markdown, applies the selected template and citation processing, and either writes LaTeX or invokes a LaTeX engine to produce PDF.

## Enhancing Export configuration

Enhancing Export invokes Pandoc through the `PDF` and `Latex` export items. The Pandoc executable is configured as:

```json
"pandocPath": {
  "win32": "pandoc"
}
```

This uses the Pandoc executable available on the Windows `PATH`. Verify from PowerShell with:

```powershell
pandoc --version
(Get-Command pandoc).Source
where.exe pandoc
```

The configured export directory is:

```json
"customDefaultExportDirectory": {
  "win32": "C:\\Users\\fleng\\Zettelkasten\\LaTeX"
}
```

### PDF export item

The `PDF` item uses Pandoc's PDF writer and `pdflatex`:

```json
{
  "name": "PDF",
  "arguments": "-f ${fromFormat} --resource-path=\"${vaultDir}/LaTeX;${vaultDir};${currentDir};${attachmentFolderPath}\" -s -o \"${outputPath}\" -t pdf",
  "customArguments": "--pdf-engine=pdflatex --template=\"C:/Users/fleng/mytexmf/tex/latex/templates/template.tex\" --citeproc --bibliography=\"${vaultDir}/media/My Library.json\"",
  "openExportedFileLocation": true,
  "openExportedFile": true,
  "runCommand": false
}
```

### LaTeX export item

The `Latex` item writes a `.tex` file:

```json
{
  "name": "Latex",
  "arguments": "-f ${fromFormat} --resource-path=\"${vaultDir}/LaTeX;${vaultDir};${currentDir};${attachmentFolderPath}\" --extract-media=\"${outputDir}\" -s -o \"${outputPath}\" -t latex",
  "customArguments": "--template=\"C:/Users/fleng/mytexmf/tex/latex/templates/template.tex\" --citeproc --bibliography=\"${vaultDir}/media/My Library.json\""
}
```

The Windows `--resource-path` value uses semicolons between path entries. The vault root is referenced through `${vaultDir}`. The current note directory remains in the resource path through `${currentDir}` so that note-local image references still resolve.

## Pandoc LaTeX template

The repository template is:

```text
pandoc/template.tex
```

The installed template used by Enhancing Export is:

```text
C:\Users\fleng\mytexmf\tex\latex\templates\template.tex
```

Install the repository copy to the configured Pandoc template path with:

```powershell
Copy-Item `
  C:\Users\fleng\vscode\Zettel\pandoc\template.tex `
  C:\Users\fleng\mytexmf\tex\latex\templates\template.tex
```

The template is based on Pandoc's default LaTeX template and contains local modifications used by mathematical notes exported from Obsidian.

First, it adds support for an extra metadata variable in the document-class option list:

```tex
$if(documentclass-format-options)$
  $for(documentclass-format-options)$
    $documentclass-format-options$$sep$,
  $endfor$
$endif$
```

Second, it loads packages used by exported mathematical notes:

```tex
\usepackage{tabularray}
\UseTblrLibrary{amsmath}
\usepackage{amssymb,amsthm}
```

Third, it processes an additional YAML metadata field, `more-header-includes`, after Pandoc's ordinary `header-includes` loop:

```tex
$if(more-header-includes)$
  $for(more-header-includes)$
    $more-header-includes$
  $endfor$
$endif$
```

This allows individual notes to add extra LaTeX setup in their YAML front matter without changing the shared template.

## MiKTeX and the local TEXMF tree

MiKTeX uses the local TEXMF root:

```text
C:\Users\fleng\mytexmf
```

The MiKTeX Console Settings page registers that directory as a user TEXMF root:

![MiKTeX TEXMF root directories](images/MYTEXMFdirectories.JPG)

The color package is installed at:

```text
C:\Users\fleng\mytexmf\tex\latex\mystylefiles\LatexColors.incl.sty
```

The repository source is:

```text
LaTeX/LatexColors.incl.sty
```

Install the repository copy to the local TEXMF tree with:

```powershell
Copy-Item `
  C:\Users\fleng\vscode\Zettel\LaTeX\LatexColors.incl.sty `
  C:\Users\fleng\mytexmf\tex\latex\mystylefiles\LatexColors.incl.sty
```

After adding or replacing files in the local TEXMF tree, refresh the MiKTeX file-name database from MiKTeX Console or run:

```powershell
initexmf --update-fndb
```

The package is used in LaTeX documents as:

```tex
\usepackage{LatexColors.incl}
```

The Pandoc template is referenced by an explicit `--template` path in the Enhancing Export configuration. The LaTeX color package is found by MiKTeX through the registered local TEXMF root.

## Example notes that use the LaTeX export path

`LaTeX.2e.0.22.0407.md` demonstrates a `more-header-includes` entry containing raw LaTeX macro material. That note uses the modified template so the extra header material reaches LaTeX during export.

`CATS202407091350.md` demonstrates a category-theory note with:

```yaml
more-header-includes:
  - \usepackage{quiver}
```

and TikZ/TikZ-CD diagram content. This is the kind of note for which the Pandoc template, LaTeX package installation, bibliography path, and resource path all matter.

## Verification commands

```powershell
pandoc --version
(Get-Command pandoc).Source
where.exe pandoc

Test-Path "C:\Users\fleng\Zettelkasten\media\My Library.json"
Test-Path "C:\Users\fleng\Zettelkasten\LaTeX"
Test-Path "C:\Users\fleng\mytexmf\tex\latex\templates\template.tex"
Test-Path "C:\Users\fleng\mytexmf\tex\latex\mystylefiles\LatexColors.incl.sty"

kpsewhich LatexColors.incl.sty
initexmf --update-fndb
```
