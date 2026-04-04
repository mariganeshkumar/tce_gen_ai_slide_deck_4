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
