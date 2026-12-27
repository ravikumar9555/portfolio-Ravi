# Ravi Kumar — Developer Portfolio

A responsive, framework-free portfolio website for GitHub Pages. No installation,
build step, package manager, backend, external assets, or API keys are required.

## Preview locally

Open `index.html` in a modern browser, or run:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000. The second page, `resume.html`, includes a print /
save-as-PDF button.

## Deploy on GitHub Pages

1. Extract the downloaded ZIP. Open the `ravi-kumar-portfolio` folder.
2. Create a **public GitHub repository** named `portfolio` (or
   `ravikumar9555.github.io` for the root personal site).
3. Upload the files inside this folder to the repository root, not the folder
   itself. Confirm that `index.html` is at the root.
4. Commit the files to the `main` branch.
5. In the repository, open **Settings → Pages**.
6. Under Build and deployment, select **Deploy from a branch**, choose
   **main / (root)**, then Save.
7. Wait for the deployment to finish. For a repository named `portfolio`, your
   site will be at https://ravikumar9555.github.io/portfolio/. The personal
   site repository `ravikumar9555.github.io` uses
   https://ravikumar9555.github.io/.

## Customize

- **Portfolio content:** edit the text in `index.html`. Project detail dialogs
  use the `details` object near the end of that file.
- **Project GitHub links:** CreatorFlow and Airline Booking System have direct
  repository links copied from the Java résumé. CodeBase AI and ScaleWatch link
  to the repositories listing until their exact URLs are supplied. Set the
  corresponding `repo` property inside the `details` object to update them.
- **Project previews:** the small UI illustrations are concepts, not real
  screenshots. Replace them with your own screenshots if desired.
- **Contact:** review the public email address and open-to-work wording.
- **Résumé:** edit `resume.html`; the button opens your browser's Print
  dialogue so you can save it as a PDF.
- **Colors:** edit the CSS variables at the beginning of `index.html`.

The portfolio combines details from Ravi's Java résumé and AI/full-stack résumé.
Phone number and unverified personal links are omitted. Review the content before
publishing publicly.

## Features

Responsive layout, keyboard-accessible menus and project details, category filters,
dark/light theme, contact links, copy-email action, and print-friendly résumé.
All visuals are locally authored HTML and CSS.
