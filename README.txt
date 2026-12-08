VIVERSE 元宇宙創作與技巧 — source package
=============================================

Contents
--------
index.html        Main page (open this after upload)
css/styles.css    Page styles
js/app.js         Page data and logic (all three languages)
images/           All screenshots and figures used by the page

How to publish on GitHub Pages
------------------------------
1. Create a new repository on GitHub (public, if you want the page visible to everyone).
2. Upload the CONTENTS of this folder (index.html, css/, js/, images/) to the
   repository root — index.html must sit at the top level, not inside a subfolder.
3. Repository Settings -> Pages -> Source "Deploy from a branch", branch "main",
   folder "/ (root)".
4. The page will be live at https://<your-username>.github.io/<repo-name>/.
   It needs an internet connection for the Google Fonts it uses.

Notes
-----
- Image files are named by content hash because the exported single-file page
  inlines them; the names do not affect how the page looks or works.
- External links (VIVERSE docs, PlayCanvas docs, Meshy/Tripo/Hunyuan, YouTube)
  are unchanged and need the internet.
- This package matches the VIVERSE teaching pack version shared 7 Dec 2026.
