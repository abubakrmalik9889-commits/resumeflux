<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/drive/1QFst7f33AorT3m1K9InsNv5ohWnfH93O

## Deploy to GitHub Pages

A prebuilt static site is available on the `gh-pages` branch. To publish it without GitHub Actions, open **Settings → Pages**, choose **Deploy from a branch**, select `gh-pages` and `/(root)`, then save.

To deploy automatically on pushes to `main`, enable GitHub Actions and choose **GitHub Actions** as the Pages source. The workflow in `.github/workflows/deploy.yml` builds and deploys the app. Actions are currently disabled for this account, so the workflow cannot run until they are enabled.

The static Pages deployment does not include a Gemini API key. Gemini-powered features require a server-side API proxy; do not add a Gemini key to the workflow, since Vite embeds client-side environment variables in public assets.

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`
