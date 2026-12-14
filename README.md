# Pradeep Kodam, PhD: personal website

This is a one-page personal website that is ready for GitHub Pages. You don't need to build or install anything.

## What's in this folder

```
index.html          the whole website: text, design and code
assets/favicon.svg  the small mitochondrion icon in the browser tab
assets/photo.jpg    (you add this) your photo for the "Beyond the bench" section
.nojekyll           tells GitHub to serve the files as they are
```

All the graphics are drawn by code inside `index.html`, so there are no image files to upload. That includes the glowing cell background, the three research illustrations, the gene network and the clickable mitochondrion. The fonts load from Google Fonts.

## Put it online with GitHub Pages (about 5 minutes)

1. Sign in at https://github.com and click **New repository**.
2. Name it **`<your-username>.github.io`**, replacing `<your-username>` with your GitHub username. Your site will then be at `https://<your-username>.github.io`. Set it to **Public** and click **Create repository**.
3. On the new repository's page, click **uploading an existing file**. Drag in everything from this folder: `index.html`, the `assets` folder, `README.md` and `.nojekyll`.
   - `.nojekyll` is a hidden file. If you can't see it, you can skip it; the site still works.
4. Click **Commit changes**.
5. Go to **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then **main** and **/(root)**, and click **Save**.
6. Wait 1 to 2 minutes, then open `https://<your-username>.github.io`.

If you'd rather use another repository name, such as `website`, the address will be `https://<your-username>.github.io/website`.

## Add your photo

1. Save a portrait photo as **`photo.jpg`**. A 4:5 shape works best, for example 800 × 1000 pixels.
2. On GitHub, open the `assets` folder, click **Add file → Upload files**, upload the photo and commit.

Until you add the photo, the site shows a "PK" placeholder.

## Edit the text

Open `index.html` on GitHub and click the pencil icon. Then search with Ctrl+F (or Cmd+F on a Mac):

| To change | Search for |
|---|---|
| Headline sentence | `class="sub"` |
| Research stories | `class="story"` |
| News items | `const news=` |
| Awards | `class="medals"` and `const more=` |
| Talks and conferences | `const stage=` and `const att=` |
| Publications | `const pubs=` |
| Skills | `const kit=` |
| Email | `mailto:` |

Each entry in the lists is one line, such as `{d:'2026',k:'Paper',h:'...'}`. Copy a line to add an item, or delete it to remove one. Keep the quotes and commas.

## Optional: your own domain

If you buy a domain, for example pradeepkodam.com, add it under **Settings → Pages → Custom domain** and follow GitHub's DNS instructions.
