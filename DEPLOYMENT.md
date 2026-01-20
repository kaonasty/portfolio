# Deployment Guide for Your Portfolio

Your portfolio is a static website (HTML, CSS, JS), which makes it very easy and free to post online. Here are the two best options:

## Option 1: Netlify (Easiest - Drag & Drop)

1.  Go to [Netlify.com](https://www.netlify.com/) and sign up/log in.
2.  Once logged in, you will see a text that says **"Drag and drop your site output folder here"** on the dashboard.
3.  Open your file explorer to `Documents/Projects` and find the `Gawe` folder.
4.  Drag the **entire `Gawe` folder** directly onto that area in the Netlify website.
5.  Netlify will upload it and give you a live URL (e.g., `optimistic-beaver-12345.netlify.app`) in seconds.
6.  (Optional) You can change the site name in "Site Settings" to something like `marco-langi.netlify.app`.

## Option 2: GitHub Pages (Best for Developers)

Since you have Git skills, this is a great professional option.

1.  **Initialize Git** (if not already done):
    Open your terminal in the `Gawe` folder:
    ```bash
    git init
    git add .
    git commit -m "Initial commit of portfolio"
    ```

2.  **Create a Repo on GitHub**:
    - Go to GitHub.com and create a new public repository (e.g., `portfolio`).
    - **Do not** initialize with checks (README, etc.), keep it empty.

3.  **Push Code**:
    Follow the instructions shown on GitHub to push your existing repository:
    ```bash
    git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
    git branch -M main
    git push -u origin main
    ```

4.  **Enable Pages**:
    - Go to your repository **Settings** > **Pages** (on the left sidebar).
    - Under **Source**, select the `main` branch.
    - Click **Save**.
    - Your site will be live at `https://YOUR_USERNAME.github.io/portfolio/` in a few minutes.

## Testing Before Deployment
Simply double-click the `index.html` file in your `Gawe` folder to open it in your local browser. Everything should work perfectly offline!
