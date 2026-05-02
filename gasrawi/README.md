# Gasrawi Website

## Deployment Instructions

### GitHub Pages
1. Upload all files in this directory to your GitHub repository
2. Go to repository Settings > Pages
3. Set Source to "Deploy from a branch"
4. Select branch and folder (/root)
5. Click Save

### Vercel
1. Upload all files to Vercel
2. The `vercel.json` file will handle routing automatically

### Files Included
- `index.html` - Main page
- `assets/` - CSS and JavaScript files
- `404.html` - GitHub Pages fallback
- `vercel.json` - Vercel routing configuration
- `.htaccess` - Apache server routing
- `.nojekyll` - Disable Jekyll processing

## Troubleshooting
If you get 404 errors:
1. Make sure all files are uploaded
2. Check that file names match exactly (case-sensitive)
3. Verify GitHub Pages is enabled and deployed
4. Clear browser cache
