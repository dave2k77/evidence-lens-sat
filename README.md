# Evidence Lens SAT

An evidence-based reading tool for SAT Reading & Writing practice. The passage is marked up the way a good tutor marks up a test booklet: choose an answer and the passage lights up to show which lines support it, which undercut it, and which claims in the answer aren't in the text at all.

## Features

- **Evidence highlighting.** Each answer choice is linked to the parts of the passage that support it (green) or undercut it (red). Claims the text doesn't back up are shown in amber, and signal words in indigo.
- **Practice and test modes,** with a running score and a status for each question.
- **Layered annotations.** Turn the evidence layers on and off.
- **Responsive layout.** On a laptop the passage stays fixed on the left, with arrows across to the question. On a phone the passage is pinned at the top and the choices scroll beneath it.
- **Light and dark themes.**

## Running it

It's a single self-contained page with no build step and no dependencies apart from Google Fonts.

```bash
# open directly
open index.html            # macOS
xdg-open index.html        # Linux
start index.html           # Windows

# or serve locally
python -m http.server 8000
```

### Hosted vs standalone

The page was built as a Claude artifact. When it is hosted on claude.ai, it uses the artifact database (`claude.use("db")`) to keep pooled answer picks and saved progress. Run standalone, that call fails safely: everything else works, but picks and progress are not shared or kept between visits.

## Project structure

```
index.html   # markup, styles and script in one file
README.md
.gitignore
```

## Licence

Proprietary. © Neuryte Learning Ltd. All rights reserved.
