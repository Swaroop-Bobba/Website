# Hello GitHub Pages

A minimalist "Hello, World!" static site ready to deploy on GitHub Pages.

## Host on GitHub Pages

1. Create a new empty repository on GitHub (do **not** initialize with a README).
2. Link and push this folder:
   ```bash
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. In your GitHub repository, go to **Settings → Pages**:
   - Under **Build and deployment → Source**, select **Deploy from a branch**.
   - Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
4. After ~1–2 minutes, your site will be live at `https://<your-username>.github.io/<your-repo>/`.
