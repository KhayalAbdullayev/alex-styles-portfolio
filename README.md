# Alex Styles Portfolio

A modern, responsive personal portfolio website showcasing UI/UX design and front-end development work. Built with semantic HTML5, CSS3, and vanilla JavaScript with a focus on accessibility, performance, and visual excellence.

## 🎨 Project Overview

This portfolio website represents the professional work of Alex Styles, a UI/UX Designer & Front-End Developer. The site features a sleek dark mode design with glassmorphism effects, smooth micro-interactions, and a fully responsive layout that adapts seamlessly across all device sizes.

### Key Features

- **Modern Dark Mode Theme**: A sophisticated color palette with gradient accents and glassmorphism effects
- **Fully Responsive**: Mobile-first architecture using CSS Grid and Flexbox
- **Accessible**: WCAG 2.1 AA compliant with proper ARIA attributes and keyboard navigation
- **Interactive Elements**: Pure JS/CSS contact modal with backdrop blur and ESC-key support
- **Micro-interactions**: Card hover elevations, smooth button transforms, and CSS tooltips
- **Performance Optimized**: No external dependencies, pure CSS/JS implementation
- **Semantic HTML5**: Proper document structure with header, nav, main, sections, and footer

## 🛠 Tech Stack

- **HTML5**: Semantic markup with proper ARIA attributes
- **CSS3**: Custom properties, Grid, Flexbox, glassmorphism, animations
- **JavaScript (ES6+)**: Modal functionality, mobile menu, smooth scrolling, keyboard navigation
- **No External Dependencies**: Pure vanilla implementation for maximum performance

## 📁 Project Structure

```
alex-styles-portfolio/
├── index.html          # Main HTML file with semantic structure
├── style.css           # Complete styling with CSS custom properties
└── README.md           # Project documentation
```

## 🚀 Getting Started

### Prerequisites

No build tools or dependencies required. Simply open the `index.html` file in any modern web browser.

### Installation

1. Clone or download this repository
2. Open `index.html` in your browser
3. Alternatively, use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js (if you have http-server installed)
   npx http-server
   ```
4. Navigate to `http://localhost:8000`

## 📱 Responsive Breakpoints

The site uses a mobile-first approach with the following breakpoints:

- **Mobile**: < 768px (single column layout)
- **Tablet**: 768px - 1023px (two column layout)
- **Desktop**: 1024px - 1279px (multi-column grid)
- **Large Desktop**: ≥ 1280px (expanded grid layout)

## ♿ Accessibility Features

- **WCAG 2.1 AA Compliant**: Proper color contrast ratios (4.5:1 for text)
- **Keyboard Navigation**: All interactive elements are focusable and operable via keyboard
- **ARIA Attributes**: Proper labels, roles, and landmarks for screen readers
- **Focus Indicators**: Clear visual feedback for keyboard focus
- **Reduced Motion**: Respects user's motion preferences
- **Semantic HTML**: Proper heading hierarchy and landmark regions

## 🎯 Sections Overview

### Hero Section
- Personal introduction with animated gradient text
- Call-to-action buttons for portfolio and contact
- Avatar placeholder with responsive sizing

### About Section
- Professional biography and philosophy
- Statistics cards with hover effects
- Two-column layout on larger screens

### Projects Section
- Grid of project cards with hover elevations
- Tech stack tags with pure CSS tooltips
- Links to live demos and source code
- Keyboard-accessible card navigation

### Skills Section
- Categorized skill display
- Hover effects on skill items
- Responsive grid layout

### Contact Modal
- Accessible dialog with proper ARIA attributes
- Backdrop blur effect
- ESC-key and click-outside to close
- Form validation and submission handling

### Footer
- Social media links with hover effects
- Copyright information
- Responsive layout

## 🤖 AI/Copilot Assistance Summary

This project was developed with AI assistance across four key phases:

### 1. Foundational CSS Architecture
- **CSS Custom Properties**: Established a comprehensive design token system with variables for colors, spacing, typography, shadows, transitions, and z-index layers
- **Dark Mode Theme**: Created a sophisticated color palette with primary, secondary, and tertiary background colors, along with text colors that ensure WCAG 2.1 AA compliance
- **Reset & Base Styles**: Implemented a modern CSS reset with proper box-sizing, smooth scrolling, and font smoothing
- **Layout System**: Built a flexible container system with max-width constraints and consistent padding

### 2. Responsive Design Implementation
- **Mobile-First Approach**: Started with single-column layouts for mobile and progressively enhanced for larger screens
- **CSS Grid Integration**: Utilized CSS Grid for project cards, skills section, and statistics with auto-fit and minmax for fluid responsiveness
- **Flexbox Layouts**: Applied Flexbox for navigation, hero section, and card content alignment
- **Breakpoint Strategy**: Implemented strategic breakpoints at 768px (tablet), 1024px (desktop), and 1280px (large desktop)
- **Fluid Typography**: Used clamp() functions for responsive font sizing that scales smoothly across viewports

### 3. UI/UX Interactions & Accessibility
- **Contact Modal**: Built an accessible dialog with proper ARIA attributes, backdrop blur, ESC-key support, and click-outside functionality
- **Micro-interactions**: Implemented card hover elevations with smooth cubic-bezier transitions, button state changes, and focus indicators
- **CSS Tooltips**: Created pure CSS tooltips for tech stack tags using data attributes and pseudo-elements
- **Keyboard Navigation**: Made all interactive elements keyboard-accessible with proper focus states and Enter/Space key handlers
- **Mobile Menu**: Developed a responsive hamburger menu with smooth slide-in animation and ARIA expanded states

### 4. Visual Enhancements & Polish
- **Glassmorphism**: Added glassmorphism effects to the sticky navbar using backdrop-filter and semi-transparent backgrounds
- **Gradient Accents**: Applied gradient text effects to headings and buttons using background-clip and -webkit-background-clip
- **Shadow System**: Created a comprehensive shadow system for depth and elevation effects
- **Smooth Transitions**: Implemented cubic-bezier timing functions for natural, polished animations
- **Hover Effects**: Added sophisticated hover states with transform, box-shadow, and color transitions
- **Accessibility Optimizations**: Included reduced motion media queries, high contrast mode support, and print styles

## 🎨 Customization Guide

### Changing Colors
Modify the CSS custom properties in the `:root` selector:

```css
:root {
    --color-accent-primary: #6366f1;
    --color-accent-secondary: #8b5cf6;
    /* Add your custom colors */
}
```

### Adding Projects
Add new project cards in the HTML following the existing structure:

```html
<article class="project-card" tabindex="0" role="article">
    <div class="project-image">...</div>
    <div class="project-content">
        <h3 class="project-title">Your Project</h3>
        <p class="project-description">Description...</p>
        <div class="project-tech">
            <span class="tech-tag" data-tooltip="Description">Tech</span>
        </div>
    </div>
</article>
```

### Modifying Breakpoints
Adjust media queries in the CSS responsive section to match your needs.

## 📄 License

This project is open source and available for personal and commercial use.

## 👤 Contact

For inquiries about this project or collaboration opportunities, please use the contact form on the website or reach out through the social media links in the footer.

---

**Built with ❤️ and modern web standards**
