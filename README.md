# Cogniva-website
# Cogniva Partners website

This is a standalone static site. Review the homepage by opening public/index.html before deploying.

## GitHub
1. Extract this ZIP. Do not upload the ZIP itself.
2. Create a new private repository named cogniva-website. Initialize it with a README so the Upload files option appears.
3. In the new repo, select Add file > Upload files. Drag in the extracted public folder (not just index.html) and commit to main. The package README is optional if the repository already has one.
4. Check that the homepage file appears as public/index.html.

## Render
In the Render dashboard, choose New > Static Site and connect cogniva-website.
- Branch: main
- Root Directory: leave blank
- Build Command: echo "No build needed"
- Publish Directory: public

The Render URL is public even if the repository is private. Test the page and the email button there before connecting cognivapartners.com. Leave all Google Workspace mail records unchanged in Squarespace.