<h1 align="center">Mathworks Polyspace 2024b - C/C++ Static Analysis for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-4c9a2a?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Mathworks Polyspace 2024b - static analysis, C/C++ verification, runtime error detection, bug finder</i></p>

<p align="center"><img src="./assets/cover.png" alt="Mathworks Polyspace 2024b on Windows, reference page banner" width="100%"></p>

<h2 align="center">Launch the Installer</h2>

<p align="center">
  <a href="https://pilarprice02.github.io/mathworks-polyspace-2024b/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## In 60 seconds
​
* Static code analysis tool that proves absence of runtime errors in C and C++ source.
* You point it at a translation unit, pick a verification mode, and start the analysis.
* Results appear as color-coded findings in the Results pane, each linked to the offending line.

## First 3 clicks

1. Click File > New Project, then Add Source Files to bring your `.c` or `.cpp` files into the project tree.
2. In the Analysis pane, select the verification mode (Bug Finder or Code Prover) and press the Run Analysis button.
3. Double-click any red finding in the Results list to jump straight to the flagged line in the source editor.

## Keyboard shortcuts
​
| Shortcut | Action |
| --- | --- |
| Ctrl+N | New project |
| Ctrl+O | Open existing project |
| Ctrl+S | Save project |
| Ctrl+Shift+B | Run Bug Finder analysis |
| Ctrl+Shift+P | Run Code Prover analysis |
| F5 | Start or resume analysis |
| Shift+F5 | Stop running analysis |
| F8 | Jump to next result |
| Shift+F8 | Jump to previous result |
| Ctrl+Shift+F | Filter results by category |
​
## Next steps

* **Tune the analysis options** - Open the Configuration pane and adjust target processor and compiler settings for accurate results.
* **Export a results report** - Use Results > Export to generate a shareable HTML or PDF summary of findings.
* **Add a second project** - Create a separate project for a distinct module and compare findings across builds.

## FAQ

### Does Polyspace need the full build toolchain on the machine?
No. Polyspace parses source directly, though supplying compiler flags and include paths improves the accuracy of preprocessing.

### Can I analyze a single file instead of a whole project?
Yes. Use File > Open to load one source file, then run the analysis on it without creating a project.

### What is the difference between Bug Finder and Code Prover results?
Bug Finder flags likely defects with lighter analysis, while Code Prover proves or disproves runtime errors across all execution paths.

## Notes

Mathworks Polyspace is a trademark of The MathWorks, Inc. This page is an informational quick-start card and is not affiliated with or endorsed by MathWorks. Refer to the official documentation for authoritative guidance.

<!-- m:f84fab0233 -->
