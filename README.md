# Question 4: Host your portfolio on GitHub Pages

## Problem
The task requires you to publish a simple web page on GitHub Pages that showcases your work, and critically, it must contain your exam email address inside a specific HTML comment block to bypass Cloudflare's email obfuscation.

## Solution Instructions

1. **Create a GitHub Repository**:
   - Go to [GitHub](https://github.com) and log in.
   - Create a new public repository (e.g., `portfolio` or generic `username.github.io`).

2. **Upload your `index.html`**:
   - I have provided an `index.html` file in this folder.
   - Edit the `index.html` file to replace `YOUR_EXAM_EMAIL@example.com` with the actual email you are using to take the exam.
   - Upload this file to the root of your new repository.

3. **Enable GitHub Pages**:
   - Go to the **Settings** tab of your repository.
   - Click on **Pages** in the left sidebar.
   - Under "Build and deployment", select the **Source** drop-down to be `Deploy from a branch`.
   - Under "Branch", select `main` (or `master`) and `/ (root)`. Click **Save**.
   - Wait 1-2 minutes for the GitHub Actions deployment to finish.

4. **Submit the URL**:
   - Once your page is live, copy the GitHub Pages URL (e.g., `https://yourusername.github.io/portfolio/`).
   - Paste this URL into the exam portal and submit. (If it errors regarding cache, you can append `?v=1` to the end of your URL when pasting).
