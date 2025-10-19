# Deployment Instructions for Netlify

## Problem: Old Version Showing After Deploy

If you're seeing the old version of your site after deploying to Netlify, follow these steps:

## Solution Steps:

### 1. Clear Netlify Cache
1. Go to your Netlify dashboard
2. Select your site
3. Go to **Site settings** > **Build & deploy** > **Build settings**
4. Click **Clear cache and retry deploy**

### 2. Clear Browser Cache
After deploying, clear your browser cache:
- **Chrome/Edge**: Press `Ctrl+Shift+Delete` (Windows) or `Cmd+Shift+Delete` (Mac)
- **Firefox**: Press `Ctrl+Shift+Delete` (Windows) or `Cmd+Shift+Delete` (Mac)
- Or use **Incognito/Private mode** to test

### 3. Hard Refresh
Try a hard refresh on your deployed site:
- **Windows**: `Ctrl+F5` or `Ctrl+Shift+R`
- **Mac**: `Cmd+Shift+R`

### 4. Check Build Logs
1. In Netlify dashboard, go to **Deploys**
2. Click on the latest deploy
3. Check the **Deploy log** to ensure build completed successfully
4. Verify it says "Site is live" at the end

## Files Updated to Prevent Caching Issues:

1. **netlify.toml** - Added cache control headers
2. **public/_headers** - Additional header configurations
3. **public/_redirects** - SPA routing configuration
4. **package.json** - Version bumped to 2.0.0

## Important Notes:

- The build output is in the `dist` folder
- All images are in `public/images` and get copied to `dist/images` during build
- The site uses client-side routing, so all routes redirect to `index.html`

## Deploy Command:
```bash
npm run build
```

## Publish Directory:
```
dist
```

## Environment Variables (if needed):
Make sure these are set in Netlify:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY`

## After Each Update:
1. Run `npm run build` locally to test
2. Commit and push to your repository
3. Netlify will auto-deploy (if connected to Git)
4. OR manually upload the `dist` folder via Netlify's deploy interface
5. Clear cache if needed using steps above
