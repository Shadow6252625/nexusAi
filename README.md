# Nexus | Advanced Solana Liquidity Protocol

A single-page application featuring an advanced Solana liquidity protocol interface with live market data, dashboard analytics, and comprehensive documentation.

## Features

- **Home Page**: Landing page with hero section, live terminal, global activity feed, and developer resources
- **Markets**: Real-time cryptocurrency market data with interactive starfield background
- **Dashboard**: Protocol overview with analytics, stats, and pool management
- **Documentation**: Project documentation and resources

## Deployment

This is a single-file application (`index.html`) that contains all pages embedded within it. Simply deploy the `index.html` file to any static hosting service:

### Netlify
1. Drag and drop `index.html` to Netlify dashboard
2. Or connect your Git repository and set the publish directory to root

### GitHub Pages
1. Push `index.html` to your repository
2. Enable GitHub Pages in repository settings
3. Set source to main branch and root directory

### Vercel
1. Import your repository
2. Vercel will automatically detect and deploy the static site

## Local Development

To run locally, simply open `index.html` in your web browser:

```bash
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

Or use a local server:

```bash
# Python 3
python -m http.server 8000

# Node.js (http-server)
npx http-server

# PHP
php -S localhost:8000
```

Then navigate to `http://localhost:8000` in your browser.

## File Structure

```
nexus/
├── index.html          # Single-file application (contains all pages)
├── README.md          # This file
└── .gitignore         # Git ignore rules
```

## Technologies Used

- HTML5
- Tailwind CSS (via CDN)
- Three.js (for 3D backgrounds)
- Iconify (for icons)
- CoinGecko API (for market data)

## License

© 2026 Nexus Labs, Inc. All rights reserved.

