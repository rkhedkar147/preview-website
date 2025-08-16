# Radiant Consulting Engineers Website

## Overview

A professional multi-disciplinary engineering consulting website for Radiant Consulting Engineers, showcasing 20 years of expertise in HVAC, Electrical, Fire Protection, Public Health, Security, and Energy Management services. The site features a modern, responsive design with separate pages for each section, smooth navigation, animated elements, and a comprehensive presentation of engineering services and project portfolio across multiple project categories including Hospitality, Residential, Commercial, Hospitals, Institutions, Infrastructure, and Industrial Warehouses.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Multi-Page Website Design**
- Pure HTML, CSS, and JavaScript implementation without frameworks
- Separate pages for each major section: Home, About, Services, Projects, and Contact
- Modular JavaScript architecture using ES6 classes for component organization
- Responsive design using CSS Grid and Flexbox for optimal cross-device compatibility
- Consistent navigation and styling across all pages

**Component Structure**
- Navigation class handles menu interactions, smooth scrolling, and mobile responsiveness
- Utility functions ($, $$) provide jQuery-like DOM selection for cleaner code
- Event-driven architecture for user interactions and scroll-based animations

**Styling Strategy**
- CSS custom properties (variables) for consistent theming and easy maintenance
- Mobile-first responsive design approach
- Professional color palette focused on blues and oranges for engineering industry appeal
- Typography hierarchy using Inter and Playfair Display fonts for modern professionalism

**Performance Optimizations**
- Smooth scroll behavior implementation
- Efficient event handling with proper cleanup
- Optimized asset loading with Google Fonts preconnect

### Navigation System

**Smooth Scrolling Implementation**
- Hash-based navigation for single-page sections
- Active section highlighting based on scroll position
- Mobile hamburger menu with proper accessibility considerations

**Responsive Design**
- Breakpoint-based layout adjustments (1024px tablet, 768px mobile, 480px small mobile)
- Touch-friendly mobile navigation with improved gesture support
- Viewport-aware sizing and spacing with optimized touch targets
- Enhanced mobile menu functionality with outside-click closing
- Landscape mode optimizations for mobile devices
- High-DPI display font smoothing

### User Experience Features

**Interactive Elements**
- Hover effects and smooth transitions throughout the interface
- Animated floating shapes for visual appeal
- Professional shadow system for depth and hierarchy

**Accessibility Considerations**
- Semantic HTML structure for screen readers
- Proper meta tags for SEO optimization
- Keyboard navigation support

## External Dependencies

### Content Delivery Networks (CDNs)
- **Google Fonts**: Inter and Playfair Display font families for typography
- **Font Awesome 6.4.0**: Icon library for UI elements and service representations

### Third-Party Services
- **Google Fonts API**: Font delivery with preconnect optimization for performance
- **Cloudflare CDNs**: Font Awesome icon delivery

### Browser APIs
- **Intersection Observer API**: Likely used for scroll-based animations and section detection
- **Window Scroll API**: Navigation highlighting and smooth scrolling functionality
- **Resize Observer**: Responsive layout adjustments