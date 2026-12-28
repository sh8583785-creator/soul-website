SOUL Articles System setup
1. Upload .pages.yml, articles.html, article.html and content/articles.json to the root/paths shown in this package.
2. Keep your existing style.css, script.js and other pages. Do not delete them.
3. Open https://app.pagescms.org and sign in with GitHub.
4. Install/authorize the Pages CMS GitHub App for the account/repository when prompted, and select sh8583785-creator/soul-website.
5. Pages CMS will read .pages.yml and show the Articles editor.
6. Create an article, fill its fields, set Published to true, and save. The save commits to GitHub; GitHub Pages deploys the new version.
Important: this CMS edits files in your public GitHub repository. Anyone can read the public website/repository, so never store passwords, private data or secrets there. Test the sample article with Published=false first.
