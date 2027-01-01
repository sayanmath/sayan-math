# Sayan Gupta — academic website

A static, responsive academic website. No packages, framework, or build command needed.

## Preview
Double-click index.html after extracting the ZIP. Keep CV.pdf next to it.

## Publish with GitHub Pages (free)
1. Sign in at https://github.com and open https://github.com/new.
2. Create a public repository named YOUR-USERNAME.github.io (replace YOUR-USERNAME with your actual GitHub username). Initialize it with a README.
3. Open the repository, choose Add file > Upload files, and upload index.html and CV.pdf from this extracted folder. Do not upload the containing folder or the ZIP itself.
4. Commit the changes to the main branch.
5. In Settings > Pages, choose Deploy from a branch; select main and /(root), then Save.
6. Once deployed, open https://YOUR-USERNAME.github.io/. It may take up to 10 minutes.
7. To update the site, open index.html in the repository, click the pencil/edit icon, edit the relevant text, and commit.

Official guide: https://docs.github.com/en/pages/quickstart

## Before publishing
- Review academic status, paper titles and publication statuses. The original CV describes you as a doctoral student; the site uses that status.
- The PDF is a public copy of your provided CV with personal phone and private email removed. It retains institutional email and the original manuscript status descriptions. Replace it with your current public CV anytime.
- The site lists arXiv versions rather than claiming journal acceptance. Update descriptions when accepted/published.
- The website uses an interactive graph illustration instead of a portrait. You can add a real photo later. No external assets or analytics are necessary.
- The ORCID is 0009-0008-2711-0353; the arXiv link is an author-name search. Your supplied Google Scholar profile is linked. Add a ResearchGate link if desired.

## Editing
The HTML file contains everything: layout, content, style, and interactive graph. To update papers, copy an existing article with class="paper" and set its year, title, authors, category and arXiv URL. Update the homepage paper count. The CSS colours are defined in :root. To replace the CV, upload a new CV.pdf using the same filename.
