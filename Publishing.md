After creating your blog you can publish it using different methods - here are the most common ones:
## ...my (S)FTP server, AWS S3 Bucket or DigitalOcean Spaces
Journal supports automatic uploading to (S)FTP servers, AWS S3 Buckets and DigitalOcean Spaces. You can activate it in Journals' settings under "Upload".

## ...Netlify
Unfortunately, Journal does not support Netlify by default. You can however create a new git repository in Journals' `public/` directory and manually commit and push changes to your blog - changes should only happen when you change Journals' settings or create or edit post.
You can now choose this git repository as your Netlify repository.

## ...GitHub Pages
See [How can I publish my blog on Netlify](#netlify).

## ...Dropbox or my WebDAV server
Dropbox and WebDAV support will be added in one of the next versions of Journal.