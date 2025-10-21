# Creative Professional Portfolio Website

## Overview
A modern, responsive portfolio website for a creative professional showcasing projects, services, and expertise. Built with React, TypeScript, and Tailwind CSS with smooth animations, dark/light mode toggle, and exceptional mobile responsiveness.

## Recent Changes
- **October 20, 2025**: Initial implementation
  - Created all frontend components with stunning visual design
  - Implemented dark/light theme toggle with smooth transitions
  - Added Hero, About, Services, Portfolio, Testimonials, Contact, and Footer sections
  - Generated professional images for hero and project showcases
  - Configured design tokens following purple and coral color scheme
  - Set up contact form with validation
  - Added smooth scroll navigation and animations

## Project Architecture

### Frontend Structure
- **React SPA** with Wouter for routing
- **Component Organization**:
  - `/components/sections/`: Main page sections (Hero, About, Services, Portfolio, Testimonials, Contact, Footer)
  - `/components/`: Reusable components (Navigation, ThemeProvider, ThemeToggle)
  - `/components/ui/`: Shadcn UI components
- **Design System**: 
  - Purple primary (#8B5CF6 variants)
  - Coral accent (#F43F5E variants)
  - Inter font family
  - Responsive breakpoints: sm, md, lg, xl
- **State Management**: React Query for data fetching, React Hook Form for forms

### Backend Structure
- **Express.js** server
- **In-memory storage** (MemStorage) for contact form submissions
- **API Routes**: Contact form submission endpoint (to be implemented)
- **Static Files**: Resume download from `/public` directory

### Key Features
1. **Responsive Design**: Mobile-first approach with smooth transitions
2. **Dark/Light Mode**: System-wide theme toggle with localStorage persistence
3. **Smooth Animations**: Scroll-based animations, hover effects, transitions
4. **Contact Form**: Validated form with error handling and success states
5. **Portfolio Showcase**: Filterable project gallery with category tags
6. **Testimonials Carousel**: Horizontal scroll with navigation controls
7. **SEO Optimized**: Meta tags, semantic HTML, Open Graph tags
8. **Downloadable Resume**: Static file serving for resume PDF

### User Preferences
- Theme preference: Default dark mode
- Design style: Modern, minimalistic with purple/coral gradient accents
- Typography: Inter for headings and body, JetBrains Mono for code
- Animations: Subtle, purposeful transitions and hover effects

### Social Media Links
- GitHub: https://github.com (placeholder)
- LinkedIn: https://linkedin.com (placeholder)
- Twitter: https://twitter.com (placeholder)

### Contact Information
- Email: ss032317@gmail.com
- Phone/WhatsApp: +91 8558020718
- Location: Barnala, Punjab, India

## Technology Stack
- **Frontend**: React 18, TypeScript, Tailwind CSS, Framer Motion
- **UI Components**: Shadcn UI, Radix UI primitives
- **Forms**: React Hook Form, Zod validation
- **Backend**: Express.js, Node.js
- **Styling**: Tailwind CSS with custom design tokens
- **Icons**: Lucide React

## Development Notes
- All images are AI-generated placeholders in `/attached_assets/generated_images/`
- Contact form currently uses mock submission (backend integration pending)
- Resume file is a text placeholder at `/public/resume.txt`
- Theme persists to localStorage for user preference retention
- Smooth scroll behavior implemented with offset for fixed navigation

## Notification Setup (Email via Gmail)

**IMPORTANT**: The contact form saves all messages to the database and sends email notifications to:
- **Email**: ss032317@gmail.com

### Current Status
✅ **Implemented**: Gmail API integration for email notifications
✅ **Connected**: Gmail integration via Replit connector
✅ **Working**: Email notifications sent automatically via Gmail API

### Email Notifications via Gmail API

The application uses **Gmail API** through Replit's Gmail integration to send email notifications:

**Setup Complete:**
1. ✅ Gmail integration connected via Replit
2. ✅ Notification service configured (`server/services/notifications.ts`)
3. ✅ Gmail client helper created (`server/services/gmail-client.ts`)
4. ✅ Email notifications working automatically

**How It Works:**
When a customer submits the contact form, the system:
1. Saves the message to the database
2. Sends an email via Gmail API to ss032317@gmail.com
3. Email includes all form details: name, email, mobile, country, subject, message
4. Uses your connected Gmail account to send notifications

**No API keys needed** - the Gmail integration handles authentication automatically through Replit's connector system.

### Admin Panel

All contact form submissions are also viewable in the **Admin Panel**:
- Access at `/admin` (or click "Admin" link in footer)
- Login with password (default: `admin123`, can be changed via `ADMIN_PASSWORD` environment variable)
- View all messages in the "Messages" tab
- See complete customer information and submission timestamps
- Manage projects, testimonials, services, and blog posts

### Environment Variables (Optional)
You can customize the notification recipient email:
```
RECIPIENT_EMAIL=ss032317@gmail.com
```

## Next Steps
- Replace placeholder social links with actual URLs (GitHub, LinkedIn, Twitter)
- Add actual professional content (bio, projects, testimonials)
- Add blog section with markdown support (optional)
- Integrate Calendly for consultation bookings (optional)
- Add analytics tracking (Google Analytics)
