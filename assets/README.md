# Assets Directory

App branding assets for the Grass Identifier landing page.

## Files

| File | Purpose |
|------|---------|
| `new-logo.png` | App logo displayed in the header |
| `favicon.png` | Browser tab icon |

## Logo Requirements

- **File name**: `new-logo.png` (configured in `config.js` as `LOGO_PATH`)
- **Recommended size**: 200x200px to 400x400px
- **Format**: PNG with transparent background (preferred)
- **Aspect ratio**: Square (1:1) works best

## Usage

The logo and favicon are referenced automatically via `config.js` and the HTML `<link rel="icon">` tags. To update:

1. Replace the image files in this directory
2. Update `LOGO_PATH` in `config.js` if using a different filename
