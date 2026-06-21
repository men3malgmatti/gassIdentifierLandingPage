# Grass Identifier Landing Page

A standalone landing page for **Grass Identifier** that meets App Store requirements.

## Features

- App Store compliant (includes Contact, Terms, Privacy links)
- Fully configurable via `config.js`
- Responsive design (mobile & desktop)
- Dynamic theming (colors from config)
- No external dependencies
- Grass-themed branding aligned with the mobile app

## Quick Start

1. **Configuration** — Already set in `config.js`:
   - `APP_NAME`: Grass Identifier
   - `LOGO_PATH`: assets/new-logo.png
   - `CONTACT_EMAIL`: monem.dakheel@gmail.com
   - `COLORS`: Matches `gassIdentifierApp/constants/theme.ts` light mode

2. **Assets** — Logo and favicon are in the `assets/` directory:
   - `new-logo.png` — App logo
   - `favicon.png` — Browser tab icon

3. **Deploy** — Upload the entire `gassIdentifierLandingPage` folder to your hosting service

## File Structure

```
gassIdentifierLandingPage/
├── config.js          # App name, colors, contact info
├── index.html         # Main marketing page
├── index.css          # Styles (CSS variables from config)
├── index.js           # Applies config to page
├── terms.html         # Terms of Service
├── privacy.html       # Privacy Policy
├── assets/
│   ├── new-logo.png   # App logo
│   ├── favicon.png    # Browser favicon
│   └── README.md      # Asset requirements
└── README.md          # This file
```

## Branding

| Item | Value |
|------|-------|
| App name | Grass Identifier |
| Primary color | `#3FA34D` |
| Primary dark | `#2E7D3A` |
| Primary light | `#6BC177` |
| Gradient | `#F1F8F2` → `#E5F1E7` → `#FFFFFF` |
| Contact | monem.dakheel@gmail.com |

## Testing Locally

```bash
# Using Python 3
python3 -m http.server 8000

# Using Node.js
npx http-server

# Then open http://localhost:8000 in your browser
```

## App Store Requirements

This landing page includes all required links for App Store compliance:

- **Contact Us** — Email link (mailto:)
- **Terms of Service** — Link to terms page
- **Privacy Policy** — Link to privacy policy page

All links are clearly visible in the footer and can be customized in `config.js`.

## Browser Support

- Modern browsers (Chrome, Firefox, Safari, Edge)
- Mobile browsers (iOS Safari, Chrome Mobile)
- CSS custom properties (CSS variables) are used for theming
