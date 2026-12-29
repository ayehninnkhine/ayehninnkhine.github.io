# Aye Hninn Khine — Academic Website

A responsive, dependency-free static website for GitHub Pages. It contains the ten sections of the Google Sites homepage: About, Research Agenda, Publications, Students, Teaching, Technical Talks, Community Services, Blog, Awards and Contact. The profile photograph was preserved from the original site's displayed photo. No remote scripts or font dependencies are required.

## Preview locally

Unzip the archive. Double-click `index.html` or serve the folder locally:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000 in a browser. A local server is recommended because navigation uses standard directory URLs.

## Deploy to the existing GitHub Pages account

Your existing personal Pages repository appears to be associated with https://ayehninnkhine.github.io/. **Do not delete your old repository or your separate course repositories.**

1. Back up or create a new branch of the existing `ayehninnkhine.github.io` repository.
2. Extract this ZIP. Copy the **contents** of its top-level folder into the repository's publishing root (not the folder itself). Commit the new files. Include the hidden `.nojekyll` file. Existing Jekyll files and old pages can be retained in the backup branch and removed from the publishing root if they cause conflicts. Preserve unrelated assets and repositories.
3. In GitHub, go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` (or your chosen publishing branch), and select **/ (root)**. Save.
5. Wait for Pages deployment, then visit https://ayehninnkhine.github.io/. Check all links and the appearance on desktop and mobile.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

If you prefer to try the site without replacing your existing homepage, deploy it first to a separate public repository such as `academic-website-preview` and enable GitHub Pages there. The provided relative page links work for project sites, although the custom 404 uses the personal-site root.

## Edit or extend

- `index.html`: homepage, biography, selected publications, education and employment.
- `publications/index.html`: full publication list, grouped by year. Add an article using the existing HTML structure. Keep its `data-year` and `data-type` aligned with the year section and the filter controls. Search and filter counts update automatically.
- `students/index.html`: categorized student directory, with reciprocal links to relevant publication records. Each of the remaining named folders contains its own `index.html`.
- `assets/style.css`: site colors, spacing, mobile breakpoints and typography.
- `assets/site.js`: mobile menu, publication filtering, and image fallback.
- `assets/profile.jpg`: profile photograph (a capture of the original displayed image, not the original full-resolution file). Replace with the original high-resolution image if available.
- `assets/favicon.png`: site's initials icon.
- `.nojekyll`: instructs GitHub Pages to serve the static HTML and assets directly.

## Migration notes

Source: https://sites.google.com/view/ayehninnkhine/ (all ten sections reviewed on 29 December 2026). The content has been reorganized and lightly edited for readability. Publication titles, status, dates, and links follow the site, with the myFineNER preprint added from arXiv. The original dataset link under myFineNER pointed to a different dataset (Myanmar-XNLI), so it was not transferred. Long consortium author lists are shortened and the linked publications contain the complete lists. Blog articles and video recordings are linked, not duplicated. Other event, awards and blog photos have not been copied; the site uses clean text-based cards instead. Student portraits supplied separately are included where matched. Check publication status, link targets, affiliations, grant dates, and any new work before publishing. No existing GitHub repository was modified.

## Student directory update

The directory includes 14 consented spreadsheet submissions plus one previously listed graduate student and three previously confirmed senior-project student authors. The two Thura Aung entries are distinct (KMUTT and KMITL). Student email addresses and form timestamps are omitted. Submitted Google Drive photo links are not embedded. Thirteen uploaded portraits are stored in `assets/students/` and displayed locally using a consistent frame; unmatched profiles retain their initials. The Tiffany Hazel filename was matched to Phoo Phoo Thit using the submitted form alias. Both Thura Aung portraits and the Sophia Hsu photo are assigned according to the website owner’s confirmation. Five profiles without supplied portraits retain initials. Publication links are based on matching names and research titles; the DAMT paper uses the spelling Hein Minn Thu, while the myFineNER preprint and submitted profile use Hein Min Thu. Review this spelling match before publishing. The previous graduate-students URL redirects to Students.

## Academic collaboration update

Hsu Nyeint Thu and Youn Thinzar list Aye Hninn Khine as co-advisor, with the main advisors specified by the website owner. GPU programming, graduate multilingual NLP, the ESIEA exchange course, and civil engineering programming now acknowledge their teaching collaborators. For recurring civil and exchange course entries, the collaborators are listed in both years. Mr. Naveed’s name is retained as supplied.
