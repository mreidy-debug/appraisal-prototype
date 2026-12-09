Appraisal Workspace v6 - static prototype

Host this whole folder as-is on any static web server (S3, Netlify, GitHub Pages, internal web server, etc.).
Keep the folder structure; the page loads files by relative path.

  index.html                         -> landing page with links to the appraisals list and the workspace
  Appraisal Workspace v6.dc.html     -> the prototype page
  Appraisals List.dc.html            -> table of appraisals (Draft / Completed / Not yet started); open it directly
  Walk-around Inspection.dc.html     -> step-by-step condition log (opened from an appraisal's side panel); saves in the browser
  Customer Offer Sheet.dc.html       -> consumer-facing offer sheet (opened by "View customer offer")
  support.js, image-slot.js          -> page runtime
  _ds/                               -> CarGurus design system CSS, fonts, bundle
  assets/                            -> vehicle photos, window sticker, CARFAX image

Notes
- It must be served over http(s); opening the file directly from disk (file://) will not work.
- The runtime loads React 18.3.1 and Babel 7.29.0 from unpkg.com, so viewers need internet access to unpkg.com.
- All data is sample/mock data. The Customize layout choice is saved in each viewer's browser.
- Quick local test: run "python3 -m http.server 8000" in this folder, then open http://localhost:8000/
