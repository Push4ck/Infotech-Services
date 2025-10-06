# Infotech Services - Resume Services Website

> Professional resume services landing page with responsive design and modern UI/UX

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Browser Support](#browser-support)
- [Responsive Breakpoints](#responsive-breakpoints)
- [Design System](#design-system)
- [Performance](#performance)
- [Credits](#credits)

## 🎯 Overview

A modern, fully responsive landing page for a professional resume writing service. The website showcases services including ATS-optimized resumes, cover letters, LinkedIn profile optimization, and interview preparation.

**Key Highlights:**

- 100% responsive across all devices (mobile, tablet, desktop)
- Modern gradient backgrounds and smooth animations
- Interactive mobile navigation menu
- Floating card elements with hover effects
- Clean, maintainable code structure

## ✨ Features

### Navigation

- **Sticky Navigation Bar**: Stays visible while scrolling
- **Desktop Menu**: Horizontal navigation with hover effects
- **Mobile Menu**: Side-sliding hamburger menu with icons
- **CTA Button**: Prominent "Get A Quote" call-to-action

### Hero Section

- **Eye-catching Title**: Large typography with custom underline effect
- **Pink Gradient Background**: Smooth color transitions
- **Student Image**: High-quality SVG with hollow circle backdrop
- **Floating Cards**:
  - Rating card (4.9 stars)
  - Counter card (260+ resumes created)
- **Dual CTA Buttons**: Primary and secondary actions

### Services Section

- **4 Service Cards**: Grid layout showcasing key offerings
- **Hover Effects**: Cards lift and change appearance on hover
- **Icon Integration**: Visual SVG icons for each service
- **Responsive Grid**: Adapts from 4 columns to single column

## 🛠 Technologies Used

- **HTML5**: Semantic markup
- **CSS3**:
  - Flexbox & Grid layouts
  - CSS Custom Properties (colors, spacing)
  - Transitions & transforms
  - Media queries
  - Linear gradients
- **JavaScript**:
  - Vanilla JS for mobile menu
  - Event listeners
  - DOM manipulation
- **Fonts**: Google Fonts (Inter)
- **Assets**: SVG graphics for scalability

## 📁 Project Structure

```
Assignment/
│
├── index.html              # Main HTML file (267 lines)
├── style.css              # All styles with comments (1,084+ lines)
├── README.md              # Project documentation
│
└── assets/
    ├── main.svg           # Hero section student image
    ├── underlines.svg     # Custom curved underline effect
    │
    ├── logo/
    │   ├── logo.svg       # Desktop logo
    │   └── logo-mobilesvg.svg
    │
    └── cards/
        ├── 1.svg          # Resume format icon
        ├── 2.svg          # Cover letter icon
        ├── 3.svg          # LinkedIn icon
        └── 4.svg          # Interview strategy icon
```

## 🚀 Installation

### Quick Start

1. **Clone or download** the project files
2. **Open** `index.html` in your browser
3. That's it! No build process required.

### Local Development

```bash
# Navigate to project directory
cd "e:\Personal\Company Projects\WebDev\Infotech Services\figma\Assignment"

# Open with live server (VS Code extension recommended)
# Or simply double-click index.html
```

### Deployment

Upload the entire folder to any web hosting service:

- GitHub Pages
- Netlify
- Vercel
- Traditional web hosting (cPanel, FTP)

## 🌐 Browser Support

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Opera (latest)
- ⚠️ Internet Explorer 11 (limited support)

## 📱 Responsive Breakpoints

| Breakpoint        | Width          | Layout Changes                       |
| ----------------- | -------------- | ------------------------------------ |
| **Desktop Large** | > 1200px       | Full 4-column grid, expanded spacing |
| **Desktop**       | 993px - 1200px | Standard desktop layout              |
| **Tablet**        | 769px - 992px  | 2-column grid, centered content      |
| **Mobile**        | 481px - 768px  | Single column, hamburger menu        |
| **Mobile Small**  | ≤ 480px        | Compact spacing, stacked layout      |

## 🎨 Design System

### Color Palette

```css
/* Primary Colors */
--primary-red: #e31e2d; /* Main brand color */
--primary-dark: #c71825; /* Hover states */

/* Backgrounds */
--pink-light: #ffc0cb; /* Gradient start */
--pink-medium: #ffb6c1; /* Gradient middle */
--pink-lightest: #ffe4e9; /* Gradient end, tags */

/* Text Colors */
--text-dark: #1a1a1a; /* Headings */
--text-medium: #2a2a2a; /* Body text */
--text-light: #666666; /* Secondary text */

/* Accent Colors */
--teal: #00bfa6; /* Rating number */
--gold: #ffd700; /* Star ratings */
--white: #ffffff; /* Cards, buttons */
--gray-light: #f8f9fa; /* Card backgrounds */
```

### Typography

```css
/* Font Family */
font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;

/* Font Weights */
--fw-regular: 400;
--fw-medium: 500;
--fw-semibold: 600;
--fw-bold: 700;
--fw-extrabold: 800;

/* Font Sizes (Desktop) */
--fs-hero-title: 58px;
--fs-section-title: 42px;
--fs-card-title: 19px;
--fs-body: 16px;
--fs-button: 14px;
```

### Spacing

```css
/* Containers */
--max-width: 1440px;
--padding-desktop: 80px;
--padding-tablet: 40px;
--padding-mobile: 24px;

/* Gaps */
--gap-large: 80px;
--gap-medium: 60px;
--gap-small: 32px;
```

## ⚡ Performance

### Optimization Techniques

- **SVG Graphics**: Scalable, lightweight images
- **CSS-only Animations**: No JavaScript animation libraries
- **Minimal HTTP Requests**: Single CSS and HTML file
- **Web Fonts Preconnect**: Faster Google Fonts loading
- **Smooth Scrolling**: Native CSS property

### Best Practices

- ✅ Semantic HTML structure
- ✅ Accessible ARIA labels
- ✅ Mobile-first responsive design
- ✅ Cross-browser compatibility
- ✅ Clean, commented code
- ✅ No external dependencies

## 🎓 Code Quality

### HTML

- ✅ Semantic elements (`<nav>`, `<section>`, `<article>`)
- ✅ Proper heading hierarchy (h1, h2, h3)
- ✅ Accessibility attributes (aria-label)
- ✅ Organized section comments
- ✅ Clean indentation (2 spaces)

### CSS

- ✅ Clear section organization with headers
- ✅ Descriptive class names (BEM-inspired)
- ✅ Comprehensive comments
- ✅ Logical property grouping
- ✅ Mobile-first media queries
- ✅ No unused styles

### JavaScript

- ✅ Clean, modular functions
- ✅ Descriptive variable names
- ✅ Event delegation patterns
- ✅ No console errors
- ✅ Cross-browser compatible

## 📝 Maintenance Guide

### Adding New Sections

1. Follow existing HTML structure
2. Add styles in appropriate CSS section
3. Include responsive breakpoints
4. Test across all device sizes

### Modifying Colors

All colors are centralized in CSS. Search and replace:

- `#E31E2D` - Primary brand color
- `#FFC0CB`, `#FFB6C1`, `#FFE4E9` - Pink gradients

### Updating Content

- **Text**: Edit directly in `index.html`
- **Images**: Replace SVG files in `assets/` folder
- **Links**: Update `href` attributes in navigation and buttons

## 🤝 Credits

- **Developer**: Push4ck
- **Design**: Infotech Services
- **Fonts**: [Google Fonts - Inter](https://fonts.google.com/specimen/Inter)
- **Icons**: Custom SVG graphics

## 📄 License

This project is part of Infotech Services assignment. All rights reserved.

---

**Last Updated**: October 2025  
**Version**: 1.0.0  
**Status**: ✅ Production Ready

For questions or support, please contact the development team.
