FONTA - installable web app
===========================
Upload this whole folder to any static host over HTTPS. Browsers then show an
"Install" option and use your logo as the tab icon.

Easiest: Netlify Drop
  1. Go to app.netlify.com/drop and drag this folder onto the page.
  2. Open the link it gives you. Create a free account to keep the site.

Also works: Cloudflare Pages, Vercel, GitHub Pages (public repos), any web server.

Installing
  Chrome / Edge (Windows, Mac, Android): the "Install app" button appears in Fonta's top bar,
    or use the install icon in the address bar.
  Safari on Mac: File > Add to Dock.   Safari on iPhone/iPad: Share > Add to Home Screen.

Notes
  - Needs internet on the first visit; after that it opens offline.
  - Projects save in the browser (Save). Use Save As to keep a .fonta.json backup.
  - Exports download as a .zip containing the font files.
  - Cloud drafts and Sign in only exist on the claude.ai version.

Vercel
  Option A (CLI, no Git needed): in this folder run
      npm i -g vercel
      vercel --prod
    Choose "Other" if asked for a framework, leave build command and output directory empty.
  Option B (Git): put these files in a GitHub repo, then Vercel > Add New > Project > Import.
    If the files sit inside a subfolder, set that subfolder as the Root Directory.
  Use the production URL (the .vercel.app address). Preview URLs can sit behind Vercel login,
  which blocks the install manifest.
