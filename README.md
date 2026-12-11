# Maryam Rahimi — academic website

A static website for GitHub Pages. No build tools, packages or installation are required.

## Upload to GitHub Pages

1. Open your personal website repository, normally `MaryamRahimiH.github.io`. Create a public repository with that name if you do not already have one.
2. Extract the ZIP on your computer.
3. Upload its **contents** to the root of your repository: `index.html`, the entire `assets` folder, `.nojekyll`, and this README. Do not upload the ZIP itself or put everything inside an extra parent folder.
4. Open **Settings → Pages**. Under **Build and deployment**, select **Deploy from a branch**, choose **main** and **/(root)**, then **Save**.
5. Open the published URL shown in Pages settings. Your personal-site URL will normally be `https://MaryamRahimiH.github.io/`.

If you already use a custom domain, retain the existing `CNAME` file. Keep unrelated project files in your repository.

## Update the CV

The existing CV from the website preview is included at `assets/Maryam-Rahimi-CV.pdf`.

Replace it with your latest PDF using **the same filename**. The navigation, introduction, Academic Journey and Contact CV links all use this one file, so no HTML edits are needed. The CV is downloaded when clicked.

After publishing, the direct PDF address on your personal site is:
`https://MaryamRahimiH.github.io/assets/Maryam-Rahimi-CV.pdf`

## Edit the website

- Text, layout, CSS and JavaScript are in `index.html`.
- Publications are stored in the editable JSON block with `id="research-output-data"`. Preserve its order to control the display order. Use the existing `papers` or `conferences` group and `interpretability`, `neuroai`, or `neuroscience` category. Each entry supports multiple links with a label, URL, and type (`paper` or `code`).
- The About Me story and timeline are plain HTML near the `ABOUT ME` comment.
- The Beyond Research paragraphs are near the `BEYOND RESEARCH` comment.
- The portrait is `assets/maryam-rahimi.webp`.
- Relative asset links work for both personal sites and project sites.

You can open `index.html` locally to review the site. Keep the `assets` folder next to it.

The diagrams are illustrative; the included wording explains that the attribution scores and positional profiles are schematic.

## GitHub documentation

- https://docs.github.com/en/pages/quickstart
- https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
