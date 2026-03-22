# One Hope Naz Tools REV005 Deploy

This folder contains the files needed for a basic static deployment to GitHub and Netlify.

## Included Files

- `index.html`
- `oh-nav-logo-color.png`
- `zones.jpg`

## GitHub Upload

1. Create a new GitHub repository.
2. Upload the contents of this folder to the repository root.
3. Confirm that `index.html` is in the root of the repo.

## Netlify Publish

1. Log into Netlify.
2. Choose `Add new site` -> `Import an existing project`.
3. Connect the GitHub repository.
4. Use the default publish settings for a static site.
5. Deploy.

## Important Note

This app currently uses client-side admin passwords inside the HTML/JavaScript. That is acceptable for prototype or internal use, but it is not secure for a truly public deployment because users can inspect the page source.

## Current Master Admin Password

- `madmin`
