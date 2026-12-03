# Mariano Daga-ang — Portfolio

Personal portfolio website for a Data Analyst / Statistical Analyst.

## Live website

https://marianodags.github.io/

## GitHub Pages deployment

- Repository: `marianodags/marianodags.github.io`
- Branch: `main`
- Publishing source: `/(root)`
- Entry point: lowercase `index.html`

## Repository structure

```
.
├── index.html
├── Index.html
├── README.md
├── .nojekyll
├── assets/
│   ├── images/
│   │   └── mariano-profile.jpg       (to be added)
│   └── documents/
│       └── resume.pdf                (to be added)
└── projects/
    └── README.md
```

The lowercase `index.html` is the GitHub Pages entry point. It currently forwards visitors to the existing `Index.html` portfolio page, preserving the current design and content.

## Assets still needed

The uploaded HTML references a profile photo and a resume. The HTML source was provided, but those binary files were not included. Add:

- `assets/images/mariano-profile.jpg`
- `assets/documents/resume.pdf`

Once uploaded, update the corresponding image and resume links in `Index.html` to use these repository-relative paths.
