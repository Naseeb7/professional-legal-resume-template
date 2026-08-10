# Legal Resume Template

A clean, modern, ATS-friendly legal resume template built with LaTeX.

The template keeps the visual design and reusable components centralized
in `resume.sty`, while candidate-specific content lives inside the
`sections/` directory.

---

## Features

- Clean, professional legal-resume layout
- ATS-friendly LaTeX structure
- Fira Sans typography
- Centralized color and spacing system
- Reusable resume components
- Modular section files
- Automatic section heading styling
- Automatic contact separators
- Automatic inline-list separators
- Clickable email and phone links
- Optional website and LinkedIn links
- Minimal page-number footer
- Easy section reordering and removal
- Designed for VS Code and LaTeX Workshop

---

## File Structure

```text
.
├── main.tex
├── resume.sty
├── README.md
└── sections/
    ├── header.tex
    ├── summary.tex
    ├── competencies.tex
    ├── practice.tex
    ├── experience.tex
    ├── education.tex
    ├── enrollment.tex
    ├── tools.tex
    ├── languages.tex
    └── professional-development.tex
```

### Main files

File Purpose

---

`main.tex` Assembles the resume and controls section order
`resume.sty` Contains the visual design and reusable components
`sections/` Contains candidate-specific resume content
`README.md` Template documentation

---

## Quick Start

1.  Open the project in VS Code.
2.  Open `main.tex`.
3.  Edit the files inside `sections/`.
4.  Replace all fictional example data.
5.  Compile `main.tex` using LaTeX Workshop.
6.  Review the generated PDF.

You normally do **not** need to modify `resume.sty`.

---

## Editing the Resume

All candidate-specific information is stored in:

```text
sections/
```

Each section file contains comments explaining what to edit and includes
fictional example data.

---

## Header

Edit `sections/header.tex`.

### Name

```latex
\resumename{First}{Last}
```

### Professional title

```latex
\resumetitle{Professional Title}
```

### Contact information

```latex
\contactline{%
    \contactitem{Bhubaneswar, Odisha}
    \contactitem{\href{tel:+911234567890}{+91 12345 67890}}
    \contactitem{\href{mailto:name@example.com}{name@example.com}}
}
```

Additional items can be added when needed:

```latex
\contactitem{\href{https://example.com}{Website}}
\contactitem{\href{https://linkedin.com/in/example}{LinkedIn}}
```

The separators are generated automatically. Do not add `\textbar`
manually.

---

## Professional Summary

Edit `sections/summary.tex`.

```latex
\summarytext{Your professional summary.}
```

Keep the summary concise and focused on professional identity, relevant
strengths, and experience.

---

## Core Competencies

Edit `sections/competencies.tex`.

```latex
\skilllist{%
    Legal Research,
    Contract Drafting,
    Litigation Support,
    Case Management
}
```

The template automatically inserts bullets between items. Do not add
bullets manually.

---

## Areas of Practice

Edit `sections/practice.tex`.

```latex
\skilllist{%
    Civil Litigation,
    Criminal Matters,
    Family Law,
    Property Disputes
}
```

Only list areas relevant to the candidate's actual experience.

---

## Experience

Edit `sections/experience.tex`.

```latex
\experience
    {Organization}
    {Dates}
    {Role}
    {Location}

\begin{resumeitems}
    \item Responsibility or achievement.
    \item Responsibility or achievement.
    \item Responsibility or achievement.
\end{resumeitems}
```

Add another `\experience` block for each position.

---

## Education

Edit `sections/education.tex`.

```latex
\resumeentry
    {Bachelor of Laws (LL.B.)}
    {2019--2022}
    {Example University}
    {Bhubaneswar, Odisha}
```

The four arguments are:

1.  Primary title
2.  Right-side metadata
3.  Secondary information
4.  Right-side secondary information

---

## Professional Enrollment

Edit `sections/enrollment.tex`.

```latex
\resumeentry
    {Example State Bar Council}
    {2023}
    {Advocate Enrollment}
    {Odisha}
```

The same generic component can be reused for other two-line records.

---

## Professional Tools

Edit `sections/tools.tex`.

```latex
\skilllist{%
    SCC Online,
    Manupatra,
    Microsoft Office,
    Legal Research Databases
}
```

---

## Languages

Edit `sections/languages.tex`.

```latex
\languageitem{English}{Fluent}
\languageseparator
\languageitem{Hindi}{Fluent}
\languageseparator
\languageitem{Odia}{Native}
```

The language uses the primary text color, the bullet uses the accent
color, and the proficiency uses the muted color.

---

## Professional Development

Edit `sections/professional-development.tex`.

```latex
\resumeentry
    {Certificate in Legal Drafting}
    {2024}
    {Example Legal Institute}
    {New Delhi, India}
```

Leave the fourth argument empty when no right-side information is
needed.

---

## Adding a New Section

Create a new file inside `sections/`, for example:

```text
sections/awards.tex
```

Then add it to `main.tex`:

```latex
\input{sections/awards}
```

The position of the `\input` command determines where the section
appears.

---

## Removing a Section

Remove its `\input` line from `main.tex`, or temporarily comment it out:

```latex
% \input{sections/languages}
```

---

## Reordering Sections

Section order is controlled entirely by `main.tex`.

No changes to `resume.sty` are required when reordering sections.

---

## Reusable Components

The template provides:

```latex
\resumename{First}{Last}
```

```latex
\resumetitle{Professional Title}
```

```latex
\contactline{%
    \contactitem{Location}
    \contactitem{Phone}
    \contactitem{Email}
}
```

```latex
\summarytext{Professional summary.}
```

```latex
\skilllist{Item One, Item Two, Item Three}
```

```latex
\experience{Organization}{Dates}{Role}{Location}
```

```latex
\begin{resumeitems}
    \item Achievement or responsibility.
\end{resumeitems}
```

```latex
\resumeentry{Primary}{Date}{Secondary}{Location}
```

```latex
\languageitem{Language}{Proficiency}
```

```latex
\languageseparator
```

---

## Customizing the Design

The design system is centralized in `resume.sty`.

### Colors

```latex
\definecolor{ink}{HTML}{20262B}
\definecolor{muted}{HTML}{68737A}
\definecolor{accent}{HTML}{245C63}
\definecolor{rule}{HTML}{D8DDDF}
```

### Spacing

Spacing is centralized in:

```text
\sectiontopspace
\sectionafterspace
\entryspace
\experienceheadspace
\experiencebulletspace
\experienceitemspace
\experienceentryspace
\compactspace
```

### Typography

The template currently uses Fira Sans.

---

## Design Principle

The template separates:

```text
main.tex
    ↓
Section order

sections/
    ↓
Candidate content

resume.sty
    ↓
Design + reusable components
```

This keeps candidate-specific content separate from the underlying
design system.

---

## Recommended Workflow

1.  Copy the template.
2.  Edit files inside `sections/`.
3.  Replace all fictional example data.
4.  Add or remove sections through `main.tex`.
5.  Compile `main.tex`.
6.  Review the generated PDF.
7.  Make final content adjustments.
8.  Export the final PDF.

---

## What Not to Change

Unless intentionally modifying the template design, avoid changing
`resume.sty`.

Do not manually add:

- Section colors
- Section spacing
- List bullets
- Contact separators
- Component font sizes

The reusable components already handle these.

---

## VS Code

Open the project in VS Code and compile `main.tex` using LaTeX Workshop.

---

## Generated Files

Generated LaTeX build artifacts generally do not need to be committed to
Git:

```text
*.aux
*.log
*.out
*.synctex.gz
*.fls
*.fdb_latexmk
```

Whether the generated PDF is committed is a project-level choice.

---

## License

Add the project's chosen license here.

If you publish this template publicly, include a `LICENSE` file in the
repository and specify the license name here.
