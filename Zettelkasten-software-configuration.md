This page documents manually maintained software configuration used with the [[Zettelkasten software inventory]]. The inventory page reports what is installed; this page records how local templates, export settings, and LaTeX support files fit together.

## Repository locations

The main repository contains the source files used by the configuration described here.

| Path | Purpose |
|---|---|
| [`templates/NewFileTemplate.md`](https://github.com/flengyel/Zettel/blob/main/templates/NewFileTemplate.md) | Obsidian Templater template for creating a new Zettel. |
| [`templates/Timestamp.md`](https://github.com/flengyel/Zettel/blob/main/templates/Timestamp.md) | Obsidian Templater template for inserting a bracketed timestamp. |
| [`templates/WikilinkTitle.md`](https://github.com/flengyel/Zettel/blob/main/templates/WikilinkTitle.md) | Obsidian Templater template for appending a linked note title after an ID-only WikiLink. |
| [`pandoc/template.tex`](https://github.com/flengyel/Zettel/blob/main/pandoc/template.tex) | Modified Pandoc LaTeX template used by LaTeX and PDF export. |
| [`LaTeX/LatexColors.incl.sty`](https://github.com/flengyel/Zettel/blob/main/LaTeX/LatexColors.incl.sty) | LaTeX color style file, intended for installation in a local TEXMF tree when used by exported documents. |

The Enhancing Export plugin settings file, `data.json`, is vault-local configuration rather than a repository source file. It contains absolute paths and should be treated as local state unless a scrubbed example is deliberately added to the repository.

## Obsidian Templater templates

### New file template

`templates/NewFileTemplate.md` is used to create a new Zettel. It prompts for an alpha keyword and a title, builds the note ID from the alpha keyword plus the current timestamp, renames the file to that ID, and writes the standard front matter and section skeleton:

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

This template implements the note-format relation described in the README: the filename is the immutable ID, the `id:` field is the same ID, the `title:` field begins with the ID followed by the note title, and the H1 contains only the note title.

### Timestamp template

`templates/Timestamp.md` inserts a timestamp of the form:

```markdown
[YYYY-MM-DD HH:mm:ss]
```

This is useful in periodic notes and other working notes where a dated log entry is needed.

### WikiLink title template

`templates/WikilinkTitle.md` operates on the current editor line. It finds an ID-only WikiLink such as:

```markdown
[[CATS.1.0.24.0416]]
```

then opens the linked note, reads its `title:` field, strips the leading ID if it matches the WikiLink target, and inserts the remaining title as plain text immediately after the WikiLink:

```markdown
[[CATS.1.0.24.0416]] Loose ends and co-loose coends
```

For `SEE ALSO` lines, the preferred portable form is still:

```markdown
[[<ID>]]  <TITLE>  
```

That keeps the WikiLink target ID-only, keeps the title outside the WikiLink, inserts two spaces after the closing `]]`, and ends the line with two spaces when a hard Markdown line break is desired in previewers.

## Export path

The export path is:

```text
Obsidian note -> Enhancing Export plugin -> Pandoc -> MiKTeX / pdflatex -> PDF or LaTeX output
```

The note supplies Markdown, Pandoc citations, image links, raw LaTeX or TikZ code blocks, and optional YAML metadata. Enhancing Export supplies the Pandoc command-line arguments. Pandoc reads the Markdown and any defaults files, then either writes LaTeX or invokes a LaTeX engine to produce PDF.

## Enhancing Export configuration

The attached Enhancing Export `data.json` is not currently aligned with the Zettelkasten vault path. It contains hard-coded `P:/` paths in the PDF and LaTeX export entries, for example:

```json
"--defaults=\"P:/Templates/defaults/export.latex.yaml\"  --bibliography \"P:/media/My Library.json\""
```

and:

```json
"--resource-path=\"P:/LaTeX:${currentDir}:${attachmentFolderPath}\""
```

It also sets the plugin environment and export directories to `P:\`:

```json
"currentDir": "P:\\",
"PDRIVE": "P:\\"
```

Those paths should be replaced before relying on PDF or LaTeX export from the current vault. Prefer plugin variables such as `${currentDir}`, `${attachmentFolderPath}`, and `${outputDir}` over hard-coded vault roots. On Windows, Pandoc resource-path components should be separated by semicolons, not by colons. A safer pattern for Windows export is therefore:

```text
--resource-path="${currentDir}/LaTeX;${currentDir};${attachmentFolderPath}"
```

A corrected LaTeX or PDF export entry should also point to the actual defaults file and bibliography file used by the current vault. If the defaults and bibliography files live inside the vault, use paths based on `${currentDir}`. If they live outside the vault, document the absolute paths deliberately.

The attached file also has:

```json
"pandocPath": {
  "win32": "C:\\Users\\fleng\\AppData\\Local\\Pandoc\\pandoc.exe"
}
```

Verify this path from PowerShell before treating it as current:

```powershell
where pandoc
pandoc --version
```

If the first command reports a different executable, update the Enhancing Export `pandocPath.win32` setting or configure the plugin to use Pandoc from `PATH`, if that works reliably.

## Pandoc defaults files

The previous version of this page linked to `export.latex.yaml` and `export.pdf.yaml` at the main repository root. Those are not current repository locations. In the attached Enhancing Export settings, the defaults file is referenced as:

```text
P:/Templates/defaults/export.latex.yaml
```

Treat the Pandoc defaults files as vault-local or machine-local until they are deliberately added to the repository. If they are added, a reasonable repository location is:

```text
pandoc/defaults/export.latex.yaml
pandoc/defaults/export.pdf.yaml
```

Pandoc defaults files are YAML or JSON bundles of Pandoc command-line options. They are the right place for stable export options such as reader extensions, citeproc settings, bibliography defaults, template paths, and LaTeX engine settings.

## Pandoc LaTeX template

The repository template is:

```text
pandoc/template.tex
```

It is based on Pandoc's default LaTeX template and contains local modifications used by Obsidian export.

First, it adds support for an extra metadata variable in the document class option list:

```tex
$if(documentclass-format-options)$
  $for(documentclass-format-options)$
    $documentclass-format-options$$sep$,
  $endfor$
$endif$
```

Second, it loads LaTeX packages used by exported mathematical notes:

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

This allows a note to keep extra LaTeX setup in its YAML front matter without modifying the shared template for every individual case.

Pandoc template lookup is Pandoc configuration, not MiKTeX configuration. Registering a directory as a MiKTeX TEXMF root makes TeX files visible to MiKTeX, but it does not by itself tell Pandoc where to find a Pandoc template. The defaults file or plugin command line should point explicitly to the repository template or to an installed copy of the template.

## Example notes that use the LaTeX export path

The note `LaTeX.2e.0.22.0407.md` demonstrates a case where a custom macro definition is placed in `more-header-includes`. The note documents the reason for disabling Pandoc's `latex_macros` extension for that use case: the macro definition should reach LaTeX as raw LaTeX rather than being expanded by Pandoc before export.

The note `CATS202407091350.md` demonstrates a category-theory note with:

```yaml
more-header-includes:
  - \usepackage{quiver}
```

and TikZ code blocks containing `tikzcd` diagrams. This is the sort of note for which the modified template, LaTeX package availability, and Pandoc resource paths matter.

## MiKTeX and the local TEXMF tree

MiKTeX must know where to find local LaTeX support files that are not installed as MiKTeX packages. On this system the local TEXMF root is:

```text
C:\Users\fleng\mytexmf
```

The MiKTeX Console Settings page registers this directory as a user TEXMF root:

![MiKTeX TEXMF root directories](images/MYTEXMFdirectories.JPG)

For LaTeX style files, use a TDS-style location under the local TEXMF root, for example:

```text
C:\Users\fleng\mytexmf\tex\latex\local\LatexColors.incl.sty
```

The repository copy of `LaTeX/LatexColors.incl.sty` is source control. MiKTeX will use an installed copy from the TEXMF tree, or another location made visible through TeX's search path.

A Pandoc template can be stored near the TEXMF tree for bookkeeping, but it is not a LaTeX package. If the template is kept at a path such as:

```text
C:\Users\fleng\mytexmf\tex\latex\templates\template.tex
```

then the Pandoc defaults file should refer to that file explicitly. Otherwise keep the template in the repository and refer to the repository path from the defaults file.

## Configuration audit items

The following items need periodic checking after moving the vault, reinstalling Pandoc, or changing LaTeX support files.

| Item | Check |
|---|---|
| Enhancing Export vault paths | Remove stale `P:/` paths unless the vault is deliberately mounted as `P:`. |
| Enhancing Export resource paths | Use semicolon-separated paths on Windows. |
| Enhancing Export Pandoc executable | Compare `pandocPath.win32` with `where pandoc`. |
| Pandoc defaults files | Decide whether defaults files are vault-local, machine-local, or repository-controlled. |
| Pandoc template | Ensure the defaults file or export command points to the actual `template.tex`. |
| MiKTeX TEXMF root | Ensure local `.sty` files are installed under the registered TEXMF root and that MiKTeX's file-name database has been refreshed when needed. |
| Wiki screenshot | Keep documentation screenshots with the Wiki page, not in the `LaTeX/` source directory. |
