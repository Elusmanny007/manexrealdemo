# Blogr Landing Page

A modern, responsive landing page for Blogr—a contemporary blogging platform built with React, Tailwind CSS, and modern frontend development practices.

## Project Overview

This capstone project demonstrates the ability to transform a UI design into a fully functional, production-ready website. The Blogr landing page showcases a professional blogging platform with an emphasis on clean design, responsiveness, and user experience.

**Design Philosophy:** Modern Minimalist with Gradient Accents
- Clean, minimalist layout with strategic gradient accents
- Professional typography with Poppins (headlines) and Inter (body)
- Smooth micro-interactions and hover effects
- Fully responsive design for mobile, tablet, and desktop
- Accessibility-first approach

## Features

### Core Features
- **Responsive Design:** Optimized for mobile, tablet, and desktop devices
- **Modern UI:** Clean, minimalist design with gradient accents and smooth animations
- **Interactive Navigation:** Mobile-friendly menu with smooth slide-in animation
- **Hero Section:** Eye-catching introduction with gradient overlays and CTA buttons
- **Feature Showcase:** Six key features displayed in an interactive grid layout
- **Pricing Section:** Three-tier pricing model with highlighted professional plan
- **Call-to-Action:** Compelling conversion section with trust badges
- **Professional Footer:** Comprehensive footer with links and social media integration

### Technical Features
- **React 19:** Latest React version with modern hooks and features
- **Tailwind CSS 4:** Utility-first CSS framework for rapid development
- **Responsive Grid System:** Mobile-first approach with breakpoints at 640px and 1024px
- **Smooth Animations:** CSS transitions and entrance animations for enhanced UX
- **Semantic HTML:** Accessible markup following WCAG guidelines
- **Clean Code Structure:** Well-organized components and consistent naming conventions

## Tech Stack

- **Frontend Framework:** React 19
- **Styling:** Tailwind CSS 4 with custom gradient accents
- **Build Tool:** Vite 7
- **Package Manager:** pnpm
- **Icons:** Lucide React
- **UI Components:** shadcn/ui
- **Routing:** Wouter

## Project Structure

```
manexdesign/
├── client/
│   ├── public/              # Static assets (favicon, etc.)
│   ├── src/
│   │   ├── components/      # Reusable components
│   │   │   ├── Header.tsx   # Navigation header with mobile menu
│   │   │   ├── Hero.tsx     # Hero section with CTA
│   │   │   ├── Features.tsx # Feature showcase grid
│   │   │   ├── Pricing.tsx  # Pricing plans
│   │   │   ├── CTA.tsx      # Call-to-action section
│   │   │   ├── Footer.tsx   # Footer with links
│   │   │   └── ui/          # shadcn/ui components
│   │   ├── pages/
│   │   │   ├── Home.tsx     # Main landing page
│   │   │   └── NotFound.tsx # 404 page
│   │   ├── App.tsx          # App routing and layout
│   │   ├── main.tsx         # React entry point
│   │   └── index.css        # Global styles and design tokens
│   └── index.html           # HTML template
├── server/                  # Express server (static serving)
├── package.json             # Dependencies and scripts
├── tailwind.config.ts       # Tailwind configuration
├── vite.config.ts           # Vite configuration
└── tsconfig.json            # TypeScript configuration
```

## Getting Started

### Prerequisites
- Node.js 18+ 
- pnpm 10+

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/manexdesign.git
cd manexdesign

# Install dependencies
pnpm install

# Start development server
pnpm dev
```

The development server will start at `http://localhost:3000`

### Available Scripts

```bash
# Development server with hot reload
pnpm dev

# Build for production
pnpm build

# Preview production build locally
pnpm preview

# Type checking
pnpm check

# Format code with Prettier
pnpm format
```

## Design System

### Color Palette
- **Primary:** `#1a1a2e` (Deep Navy)
- **Secondary:** `#ff6b6b` (Coral Red)
- **Accent:** `#4ecdc4` (Teal)
- **Background:** Off-white to light gray gradient
- **Text:** Dark slate for readability

### Typography
- **Headlines:** Poppins Bold (700) for h1-h6
- **Body:** Inter Regular (400) with 1.6 line-height
- **Font Sizes:** Responsive scaling from mobile to desktop

### Spacing System
- Base unit: 1rem (16px)
- Responsive padding: 1rem (mobile), 1.5rem (tablet), 2rem (desktop)
- Container max-width: 1280px

### Animation Guidelines
- **Entrance animations:** 300-350ms with ease-out timing
- **Hover effects:** 150-200ms for interactive elements
- **Mobile menu:** 250ms slide-in animation
- **Easing curve:** `cubic-bezier(0.23, 1, 0.32, 1)` for snappy feel

## Responsive Breakpoints

- **Mobile:** 0px - 639px (default)
- **Tablet:** 640px - 1023px (md breakpoint)
- **Desktop:** 1024px+ (lg breakpoint)

All sections are optimized for each breakpoint with appropriate spacing, typography, and layout adjustments.

## Accessibility Features

- **Semantic HTML:** Proper heading hierarchy and semantic elements
- **Color Contrast:** WCAG AA compliant contrast ratios
- **Keyboard Navigation:** All interactive elements are keyboard accessible
- **Focus States:** Visible focus rings for keyboard users
- **ARIA Labels:** Proper ARIA attributes where needed
- **Mobile Menu:** Accessible navigation with proper button semantics

## Performance Optimizations

- **Code Splitting:** Lazy-loaded components for faster initial load
- **Image Optimization:** Optimized gradient overlays instead of heavy images
- **CSS Efficiency:** Tailwind's PurgeCSS removes unused styles
- **Smooth Scrolling:** Hardware-accelerated animations using transform and opacity
- **Responsive Images:** Appropriate sizing for different devices

## Browser Support

- Chrome/Edge: Latest 2 versions
- Firefox: Latest 2 versions
- Safari: Latest 2 versions
- Mobile browsers: iOS Safari 12+, Chrome Mobile

## Deployment

### GitHub Pages
1. Build the project: `pnpm build`
2. Push to GitHub repository
3. Enable GitHub Pages in repository settings
4. Select `main` branch and `/root` folder

### Netlify
1. Connect GitHub repository to Netlify
2. Set build command: `pnpm build`
3. Set publish directory: `dist`
4. Deploy automatically on push

### Vercel
1. Import project from GitHub
2. Framework: Vite
3. Build command: `pnpm build`
4. Output directory: `dist`

## Git Workflow

The project follows a clean commit history with organized commits:

```bash
# Feature branches
git checkout -b feature/component-name

# Commit messages follow convention
git commit -m "feat: add new component"
git commit -m "fix: resolve responsive issue"
git commit -m "style: update color palette"

# Push to GitHub
git push origin feature/component-name
```

## Future Enhancements

- [ ] Blog post listing page
- [ ] Individual blog post pages
- [ ] User authentication system
- [ ] Comment system
- [ ] Search functionality
- [ ] Dark mode toggle
- [ ] Advanced analytics dashboard
- [ ] Email newsletter signup
- [ ] Social sharing features
- [ ] Performance monitoring

## Testing

Currently, the project includes manual testing for:
- Responsive design across devices
- Cross-browser compatibility
- Accessibility compliance
- Animation smoothness
- Link functionality

Future improvements will include automated testing with Vitest and React Testing Library.

## Code Quality

- **TypeScript:** Full type safety throughout the codebase
- **Linting:** ESLint configured for code consistency
- **Formatting:** Prettier for consistent code style
- **Pre-commit Hooks:** Husky configured for automated checks

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For questions, issues, or suggestions, please:
1. Check existing issues on GitHub
2. Create a new issue with detailed description
3. Include screenshots or videos for UI-related issues
4. Provide browser and device information for compatibility issues

## Acknowledgments

- **Frontend Mentor:** Challenge design and specifications
- **Tailwind CSS:** Utility-first CSS framework
- **React:** JavaScript library for building UI
- **shadcn/ui:** High-quality component library
- **Lucide React:** Beautiful icon library

---

**Project Status:** ✅ Complete and Ready for Deployment

**Last Updated:** June 2, 2026

**Version:** 1.0.0
