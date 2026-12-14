# Portfolio site (static, GitHub Pages)

No build step: plain HTML and CSS. Upload the contents of this folder as it is.

## Publish on GitHub Pages

1. Create a GitHub account (github.com) if you do not have one.
2. Create a new repository. Name it `<your-username>.github.io` if you want the short
   address `https://<your-username>.github.io/`. Any other name also works, and the site
   will be at `https://<your-username>.github.io/<repo-name>/`.
3. Upload every file and folder in this directory to the repository root
   (drag and drop on the repository page works, or use git).
4. Open Settings -> Pages. Under "Build and deployment" choose
   Source: "Deploy from a branch", Branch: `main`, Folder: `/ (root)`, then Save.
5. Wait a minute or two. The site is then live at the address above.
6. Put that address in your CV and in the LinkedIn profile (Website field).

## Editing

- Home page: `index.html` (English), `ar/index.html` (Arabic).
- Project pages: `projects/<name>.html`, Arabic versions in `ar/projects/<name>.html`.
- Images: `assets/img/`. Keep the file names or update the `src` in the page.
- Style: `assets/css/style.css`.
- Do not delete `.nojekyll` (it stops GitHub from processing the files).

## Notes

- Text is written from what is in the images and the model files. No dimensions,
  materials or test results are claimed anywhere. Add real numbers only when you
  have them.
- The graduation project page has a placeholder where drawings or renders can go.
