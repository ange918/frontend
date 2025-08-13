# Portfolio Project

## Overview

This is a personal portfolio website for a frontend developer, built as a static single-page application. The site showcases the developer's work, skills, and experience through various sections including an about page, portfolio gallery, certificates, tech stack, and contact form. It features a modern dark theme with purple accent colors and includes interactive elements like a guest book and animated statistics counters.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Static Single-Page Application**: Built with vanilla HTML, CSS, and JavaScript without any frameworks
- **Responsive Design**: Mobile-first approach with CSS Grid and Flexbox for layout
- **Component-Based Structure**: Modular JavaScript functions for different features (navigation, animations, portfolio filters, contact form, guest book)
- **CSS Variables**: Centralized theming system for consistent colors and styling across the application

### Design System
- **Dark Theme**: Primary dark background (#0F172A) with purple accent colors (#6B46C1, #8B5CF6, #A855F7)
- **Typography**: Google Fonts Poppins with multiple weights (300-700)
- **Icons**: Font Awesome 6.0.0 for consistent iconography
- **Animations**: CSS transitions and JavaScript-powered scroll animations for enhanced user experience

### Navigation System
- **Fixed Navigation Bar**: Sticky header with blur effect and transparency
- **Smooth Scrolling**: JavaScript-powered smooth scrolling between sections
- **Mobile Responsive**: Hamburger menu for mobile devices with toggle functionality
- **Active State Tracking**: Dynamic highlighting of current section in navigation

### Interactive Features
- **Portfolio Filtering**: JavaScript-based filtering system for project categories
- **Contact Form**: Client-side form handling with validation
- **Guest Book**: Interactive guest book functionality with local storage or backend integration
- **Statistics Counters**: Animated number counters for displaying achievements
- **Scroll Animations**: Intersection Observer API for triggering animations on scroll

### File Organization
- **index.html**: Main HTML structure with semantic sections
- **styles.css**: Complete styling with CSS custom properties and responsive design
- **script.js**: All JavaScript functionality organized into modular functions

## External Dependencies

### CDN Services
- **Google Fonts**: Poppins font family with multiple weights
- **Font Awesome**: Version 6.0.0 for icons via CDN

### Potential Integrations
- **Local Storage**: For guest book entries and user preferences
- **Form Handling**: May integrate with form submission services
- **Analytics**: Potential Google Analytics integration for visitor tracking

### Browser APIs
- **Intersection Observer**: For scroll-triggered animations
- **Scroll API**: For smooth scrolling navigation
- **DOM API**: For dynamic content manipulation and event handling