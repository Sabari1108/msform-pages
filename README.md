# Microsoft Form on GitHub Pages

This repository hosts a simple webpage that embeds a Microsoft Form using an `<iframe>`.

## How to use
1. Create a new public repository on GitHub (or private with GitHub Pages visibility enabled).
2. Add the files from this folder to the root of the repository.
3. Commit and push.
4. In **Settings → Pages**, choose **Deploy from a branch** and set:
   - **Branch:** `main`
   - **Folder:** `/` (root)
5. Click **Save**. Your site will be available at `https://<your-username>.github.io/<repo-name>/`.

### Replace the Form URL (optional)
If you have a different Microsoft Form URL, edit `index.html` and replace the `src` attribute of the iframe.

### Notes
- Ensure your Microsoft Form’s sharing settings allow responses from the intended audience (e.g., *Anyone with the link can respond* if public).
- GitHub Pages may take a minute to deploy after you push changes.
