# Personal Portfolio Website

A beautiful, interactive personal story website showcasing my journey, experiences, and fun facts. Built with HTML, CSS, and vanilla JavaScript.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Smooth Animations**: Elegant transitions and slide animations
- **Dark Theme**: Modern dark interface with gradient overlays
- **Interactive Flip Cards**: Hover to flip between first impressions and reality
- **Keyboard Navigation**: Arrow keys to navigate between slides
- **Dot Navigation**: Quick navigation using indicator dots

## Pages/Slides

1. **Introduction** - About my role at Fidelity Investments
2. **My Journey** - Timeline from birth through current role (Malaysia → India → Tamil Nadu → Bangalore → VIT Vellore → Fidelity)
3. **Impressions** - Interactive flip cards showing first impressions vs. reality
4. **Fun Facts** - Interesting facts about me

## How to Use

### Local Development
1. Clone the repository
2. Open `index.html` in your web browser
3. Navigate using:
   - **Next/Previous buttons** at the bottom
   - **Dot indicators** at the top
   - **Arrow keys** (← →) on your keyboard

### GitHub Pages Deployment

1. Push this repository to GitHub
2. Go to your repository settings
3. Navigate to **Pages**
4. Select **Deploy from a branch**
5. Choose **main** branch and root directory
6. Save and wait for deployment
7. Your site will be available at `https://yourusername.github.io/repository-name`

## File Structure

```
.
├── index.html      # Main HTML file with slide structure
├── styles.css      # All styling and animations
├── script.js       # Slide navigation functionality
├── .gitignore      # Git ignore file
└── README.md       # This file
```

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with gradients, transforms, and animations
- **JavaScript**: Vanilla JS for interactivity (no dependencies)

## Features Breakdown

### Animations
- Fade-in title animations
- Slide-up content animations
- Staggered timeline items
- Smooth slide transitions
- 3D flip card effects on hover

### Responsive Design
- Breakpoint at 768px for mobile
- Flexible grid layouts
- Adjusted font sizes for smaller screens
- Touch-friendly button sizing

### Accessibility
- Keyboard navigation support
- High contrast colors for readability
- Semantic HTML structure
- Proper heading hierarchy

## Color Scheme

- **Primary Dark**: `#0a0e27`
- **Secondary Dark**: `#1a1f3a`
- **Accent Blue**: `#00d9ff`
- **Accent Purple**: `#7c3aed`
- **Text Light**: `#e0e7ff`

## Browser Support

- Chrome/Chromium (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Customization

To customize this site:

1. **Edit content**: Modify text in `index.html`
2. **Change colors**: Update CSS variables in `styles.css` (`:root` section)
3. **Add more slides**: Duplicate slide structure in `index.html` and update JavaScript
4. **Modify animations**: Adjust timing and effects in `styles.css`

## License

Feel free to use this template for your own portfolio!

## Notes

- All content can be customized in the HTML file
- Images and media can be added by modifying the fact cards or other sections
- The site is fully self-contained (no external CDN dependencies)
