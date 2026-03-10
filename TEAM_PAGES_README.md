# TEDxCCNUST Team Pages - Documentation

## Overview
This is a complete team web page system with individual pages for each of the 5 TEDxCCNUST teams, plus a central hub page.

## Files Created

### HTML Files
1. **starring-team.html** - Starring Committee page
2. **marketing-team.html** - Marketing Team page
3. **speaker-team.html** - Speaker Curation Team page
4. **volunteer-team.html** - Volunteer Team page
5. **sponsorship-team.html** - Sponsorship Team page
6. **committee.html** - All Teams Hub page (central repository for all teams)

### CSS Files
- **team-style.css** - Complete styling for all team pages with:
  - Modern, professional glassmorphism design
  - Smooth animations and transitions
  - Responsive grid layouts
  - Mobile, tablet, and desktop support
  - Dark theme with red accents

### JavaScript Files
- **team-script.js** - Interactive features including:
  - Mobile navigation toggle
  - Scroll reveal animations
  - Counter animations for achievements
  - Progress bar animations
  - Smooth scrolling
  - Form handling
  - Parallax effects
  - Scroll-to-top button

## Features Included

### Design & Layout
- ✅ Clean, modern, responsive UI design
- ✅ Professional glassmorphism style with gradients
- ✅ Smooth animations and hover effects
- ✅ Mobile, tablet, and desktop responsive layouts
- ✅ Consistent branding across all pages

### Page Structure (Each Team Page Contains)
1. **Header/Navbar** - Logo + Navigation menu with team dropdown
2. **Hero Section** - Team icon, title, subtitle, and description
3. **About Section** - Team mission, vision, and values
4. **Team Members Section** - Member cards with roles and social links
5. **Roles & Responsibilities** - Key responsibilities with icons
6. **Skills Section** - Animated progress bars showing competencies
7. **Achievements Section** - Counter animations for key metrics
8. **Contact Section** - Contact info and contact form
9. **Footer** - Navigation links and copyright

### Technical Features
- ✅ Semantic HTML5 structure
- ✅ CSS Flexbox and Grid layouts
- ✅ Smooth scrolling navigation
- ✅ JavaScript animations:
  - Fade-in animations
  - Scroll reveal effects
  - Counter animations
  - Progress bar fills
  - Hover effects
- ✅ Button hover animations
- ✅ Image zoom effects on hover
- ✅ Form validation
- ✅ Mobile hamburger menu

## How to Customize

### 1. Add Team Member Photos
Replace the `<i class="fas fa-user-circle"></i>` with actual images:
```html
<div class="member-image">
    <img src="path/to/member-photo.jpg" alt="Member Name">
</div>
```

### 2. Update Contact Information
Edit the contact section email addresses:
- starring@tedxccnust.com
- marketing@tedxccnust.com
- speakers@tedxccnust.com
- volunteers@tedxccnust.com
- sponsorship@tedxccnust.com

### 3. Modify Team Icons
Change the Font Awesome icons to match your preference:
- Starring: `fa-star`
- Marketing: `fa-megaphone`
- Speakers: `fa-microphone-alt`
- Volunteers: `fa-hands-helping`
- Sponsorship: `fa-handshake`

### 4. Update Skills & Achievements
Edit the progress bar percentages and achievement numbers:
```html
<div class="progress-fill" style="width: 94%"></div>
```

```html
<div class="achievement-number" data-target="15" data-suffix="+">0</div>
```

### 5. Customize Colors
Edit `:root` variables in team-style.css:
```css
:root {
    --primary-red: #dc2626;
    --dark-bg: #1a1a1a;
    --light-text: #ffffff;
    --secondary-text: #cccccc;
}
```

## Navigation Structure

### Main Hub (committee.html)
- Central page showcasing all 5 teams
- Team cards with descriptions
- Organizational chart
- "Join Our Team" section
- Links to individual team pages

### Individual Team Pages
- Each has complete team information
- Can be accessed from:
  - committee.html (team cards)
  - Navigation dropdown menu
  - Direct URL (e.g., starring-team.html)

## Responsive Breakpoints
- **Desktop**: Full layout with all features
- **Tablet (≤768px)**: Grid adjusts to 1-2 columns
- **Mobile (≤480px)**: Single column, optimized touch targets

## Browser Compatibility
- Chrome/Edge: Full support
- Firefox: Full support
- Safari: Full support
- Mobile browsers: Full support

## Performance
- Pure HTML, CSS, and Vanilla JavaScript
- No external frameworks or heavy libraries
- Lightweight Font Awesome icons
- Smooth animations using CSS transforms
- Optimized for fast load times

## How to Link from Main Site
Add links to committee.html and individual team pages from your main index.html:

```html
<a href="committee.html">All Teams</a>
<a href="starring-team.html">Starring Committee</a>
<a href="marketing-team.html">Marketing Team</a>
<a href="speaker-team.html">Speaker Curation</a>
<a href="volunteer-team.html">Volunteer Team</a>
<a href="sponsorship-team.html">Sponsorship Team</a>
```

## Future Enhancements
- Add actual team member photos
- Integrate backend for dynamic content
- Add team member individual profile pages
- Social media integration
- Event calendar integration
- Achievement statistics tracking

## Support
For questions or modifications, refer to the inline HTML comments and CSS class documentation.

---
Created for TEDxCCNUST 2026 - Ideas Worth Spreading
