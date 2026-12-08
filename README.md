# Globenet RWA email signature generator

A single web page for making a Globenet RWA email signature. Fill in your details, choose a size, click **Copy signature** and paste it into your Gmail or Outlook signature settings.

## Files

- `index.html` is the whole generator, with no build step.
- `images/globenet-rwa-logo.png` is the logo on its rounded white card.
- `images/linkedin-icon.png` is the LinkedIn icon.

When the page runs on a website, signatures copied from it link to the images in `images/` on that site, so the pictures also show in Gmail. Keep the two image files at those paths.

## Publishing on Vercel

1. Put these files in a GitHub repository.
2. In Vercel, choose **Add New → Project**, import the repository and set **Framework Preset** to **Other**. Leave the build settings empty.
3. Click **Deploy**.

Every change pushed to the repository goes live automatically.
