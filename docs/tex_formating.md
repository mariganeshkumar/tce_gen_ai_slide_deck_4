# Text Formatting Guidelines

## Slide Numbering in LaTeX
To help with navigation and reference, slide numbers should be added as comments to the `\begin{frame}` command.

### Rules:
1.  **Format**: Append ` % Slide N` to the line containing `\begin{frame}`.
2.  **Top-level Frames Only**: Only number frames that are part of the main presentation flow. Skip frames inside templates like `\AtBeginSection`.
    *   *Implementation Heuristic*: In source code, top-level frames usually start at the beginning of the line (no leading whitespace), while template frames are often indented.
3.  **Order**: Sequential numbering starting from 1.
4.  **No Commented Out Slides**: Remove any commented out slides from the source file.

### Example:
```latex
\begin{frame} % Slide 1
  \titlepage
\end{frame}

\begin{frame}{Why Sequence Learning Matters} % Slide 2
  ...
\end{frame}
```

## Slide Aspect Ratio
The presentation uses a 16:9 aspect ratio, which provides more horizontal space than the standard 4:3 ratio.

### Rules:
1.  **Setting**: Ensure `\documentclass[aspectratio=169]{beamer}` is used in the main file.
2.  **Layout**: Take advantage of the extra width for wide diagrams (e.g., TikZ diagrams showing sequential steps).
3.  **Compilation Warnings**: Since LaTeX's default box calculations might still assume a standard width in some contexts, slight "Overfull \hbox" warnings (e.g., less than 15-20pt) can be ignored if the content fits visually on the 16:9 slide.
