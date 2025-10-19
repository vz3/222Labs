# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a 222Labs website built with Astro 5, a static site generator optimized for content-focused websites. The site serves as a minimal landing page for the company with branding and contact information.

## Development Commands

```bash
# Install dependencies
npm install

# Start development server (localhost:4321)
npm run dev

# Build for production (outputs to ./dist/)
npm run build

# Preview production build locally
npm run preview

# Run Astro CLI commands
npm run astro ...
npm run astro -- --help
```

## Project Architecture

### Core Structure
- **Pages**: All routes live in `src/pages/` as `.astro` files
  - `index.astro` - Main landing page with 222Labs branding
  - `bravo2.astro` - Experimental prototype viewer with embedded Figma iframe
- **Layouts**: Shared page templates in `src/layouts/`
  - `Layout.astro` - Base layout with SEO meta tags, Open Graph configuration, and global styles
- **Public Assets**: Static files served directly from `public/`
  - Brand assets: `logo.svg`, `favicon.svg`, `og-image.png`
  - Security headers via `_headers` (Netlify/CDN format)
  - SEO configuration via `robots.txt`

### Build System
- **Framework**: Astro 5 (static site generation)
- **TypeScript**: Strict mode enabled via `astro/tsconfigs/strict`
- **Image Processing**: Sharp library for image optimization

### Scripts
- `scripts/generate-og-image.js` - Generates Open Graph social media preview image (1200×630) from logo SVG using Sharp

## Architecture Patterns

### Component-First Design
Each `.astro` file combines:
- Frontmatter (JavaScript/TypeScript logic)
- HTML markup with component syntax
- Scoped CSS styles

### SEO & Performance
The site implements comprehensive SEO best practices:
- Semantic HTML with proper ARIA labels
- Open Graph meta tags for social sharing
- Security headers configured in `public/_headers`
- Image optimization with `loading`, `decoding`, and `fetchpriority` attributes
- Accessible email obfuscation pattern (anti-spam protection)

### Styling Approach
- Scoped component styles using Astro's `<style>` blocks
- CSS custom properties defined in Layout.astro root (`:root`)
- Modern CSS features: `clamp()`, `dvh` units, logical properties (`inset-inline`, `inset-block-end`)
- System font stack for optimal performance

## Key Technical Details

### Email Protection Pattern
The contact email on the homepage uses JavaScript obfuscation to prevent bot harvesting while remaining accessible. The pattern splits the email into segments and reconstructs it on click.

### Branding Colors
- Background: `#FFF2E6` (warm off-white)
- Text: `#333333` (dark gray)
- Theme color: `#EEEEEE` (for browser UI)

### Responsive Design
The site uses fluid typography and container sizing:
- Logo: `min(50rem, 90vw)` for responsive scaling
- Typography: `clamp()` functions for fluid font sizing
- Viewport-relative units for consistent mobile/desktop experience

## Important Conventions

1. **Component Files**: All `.astro` components use frontmatter for logic, followed by template, followed by scoped styles
2. **Asset References**: Static assets in `public/` are referenced with absolute paths (e.g., `/logo.svg`)
3. **TypeScript**: Strict type checking is enabled; always maintain type safety
4. **Accessibility**: Maintain semantic HTML and ARIA labels for all interactive elements
