# Netlify Deployment

This project is a static site and can be deployed directly on Netlify with no build command.

## Netlify settings

- Build command: leave empty
- Publish directory: `.`

## After deploy

1. Open `Site configuration` -> `Domain management` and add your custom domain.
2. Replace `https://your-domain.com` in `robots.txt` and `sitemap.xml`.
3. Update canonicals and Open Graph URLs in the HTML files to the real domain.
4. Submit `https://your-domain.com/sitemap.xml` in Google Search Console.

## Important

Search Console can only index the live deployed site, not local files.
