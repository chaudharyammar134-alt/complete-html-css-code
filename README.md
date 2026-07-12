# Complete HTML & CSS Code

A collection of my HTML and CSS practice work, organized around the 17 lessons in the SuperSimpleDev HTML & CSS course.

## Featured project

- **YouTube homepage clone** — a video grid with a fixed header, sidebar navigation, tooltips, and local media assets.

## Repository structure

```text
.
|-- index.html
|-- styles.css
|-- course-exercises/
|   |-- lesson-01/
|   |-- ...
|   `-- lesson-17/
|-- assets/images/
`-- official-super-simple-dev-course/  # Git submodule reference
```

`course-exercises` contains my own practice code. `official-super-simple-dev-course` is a Git submodule pointing to the original SuperSimpleDev repository so its authorship and history remain intact.

## Download with the official reference

Clone the repository and initialize its submodule:

```bash
git clone --recurse-submodules REPOSITORY_URL
```

If you already cloned it without submodules:

```bash
git submodule update --init --recursive
```

## Run locally

No build step is required. Open `index.html` in a browser or serve the folder with a static web server.

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Attribution

Course video: [HTML & CSS Full Course — Beginner to Pro](https://youtu.be/G3e-cpL7ofc).

Course repository: [SuperSimpleDev/html-css-course](https://github.com/SuperSimpleDev/html-css-course).
