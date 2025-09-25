# Sana Shaikh - Personal Portfolio Website

A modern, elegant, and responsive personal portfolio website built with HTML, CSS, and JavaScript. This portfolio showcases Sana's skills as a full-stack software engineer with a beautiful aesthetic design featuring soft pinks and yellows.

## ✨ Features

- **Modern Design**: Clean, elegant aesthetic with soft shadows and rounded corners
- **Responsive Layout**: Beautiful on all devices - mobile, tablet, and desktop
- **Smooth Animations**: Subtle fade-in effects and hover animations
- **Interactive Elements**: Mobile-friendly navigation, smooth scrolling, and form handling
- **Professional Sections**: About, Skills, Projects, Resume download, and Contact
- **Beautiful Color Palette**: Aesthetic pinks and yellows with muted tones
- **Typography**: Modern fonts (Inter and Poppins) for excellent readability
- **Comprehensive Skills**: 4 skill categories covering Backend, Frontend, DevOps, and Methodologies
- **Real Experience**: Updated with actual work history at Harris Computer, GEP Worldwide, and ERB Private Limited

## 🎨 Design Philosophy

The portfolio reflects Sana's clear, grounded, and approachable personality with:
- Soft, witty tone throughout the content
- Smart one-liners like "Building reliable code and ambitious dreams"
- Light and airy aesthetic that's modern but not sterile
- Subtle animations that enhance user experience without being distracting

## 🚀 Getting Started

### Prerequisites
- A modern web browser
- Basic knowledge of HTML/CSS/JavaScript (for customization)

### Installation
1. Clone or download the project files
2. Open `index.html` in your web browser
3. The website will load with all functionality intact

### File Structure
```
portfolio/
├── index.html          # Main HTML structure
├── styles.css          # CSS styling and animations
├── script.js           # JavaScript functionality
├── README.md           # This file
└── resume.pdf          # Resume file (add your own)
```

## 🎯 Customization Guide

### Personal Information
Update the following in `index.html`:
- Name and title in the hero section
- About section content
- Skills and technologies
- Project details and descriptions
- Contact information and social media links

### Colors
The color palette is defined in CSS variables at the top of `styles.css`:
```css
:root {
    --primary-pink: #FFB3D1;
    --secondary-pink: #FFE5F1;
    --accent-pink: #FF8BA7;
    --primary-yellow: #FFE5B4;
    --secondary-yellow: #FFF4D4;
    --accent-yellow: #FFD93D;
    /* ... more colors */
}
```

### Content Updates
- **Hero Section**: Update tagline, buttons, and personal introduction
- **About Section**: Modify experience description, stats, and personal story
- **Skills**: Add/remove skill categories and individual skills
- **Projects**: Update project cards with your own work
- **Contact**: Update location, availability, and social media links

### Adding Your Resume
1. Replace `resume.pdf` with your actual resume file
2. Ensure the filename matches the link in the HTML
3. The download button will automatically work

## 📱 Responsive Design

The website is fully responsive and includes:
- Mobile-first design approach
- Hamburger menu for mobile navigation
- Optimized layouts for all screen sizes
- Touch-friendly interactive elements

## 🎭 Animations and Interactions

- **Scroll Animations**: Elements fade in as you scroll
- **Hover Effects**: Interactive feedback on buttons and cards
- **Smooth Scrolling**: Navigation links smoothly scroll to sections
- **Typing Effect**: Hero tagline types out on page load
- **Parallax**: Subtle parallax effect on the hero section

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📧 Contact Form

The contact form includes:
- Form validation
- Success/error notifications
- Responsive design
- Email format validation

**Note**: The form currently shows a success message but doesn't actually send emails. To make it functional, you'll need to:
1. Set up a backend service (e.g., Netlify Forms, Formspree)
2. Update the form action and method
3. Or integrate with your preferred email service

## 🚀 Deployment

### GitHub Pages
1. Push your code to a GitHub repository
2. Go to Settings > Pages
3. Select source branch and folder
4. Your portfolio will be available at `username.github.io/repository-name`

### Netlify
1. Drag and drop your project folder to Netlify
2. Your site will be deployed instantly
3. Custom domain can be added in settings

### Vercel
1. Connect your GitHub repository
2. Deploy with one click
3. Automatic deployments on push

## 🎨 Customization Tips

### Adding New Sections
1. Copy an existing section structure
2. Update the content and styling
3. Add navigation link in the navbar
4. Update the CSS for consistent styling

### Changing Fonts
1. Update Google Fonts link in HTML head
2. Modify font-family in CSS variables
3. Ensure fallback fonts are included

### Adding More Projects
1. Duplicate the project card structure
2. Update content, technologies, and links
3. The grid will automatically adjust

## 🔧 Troubleshooting

### Common Issues
- **Images not loading**: Check file paths and ensure images exist
- **Fonts not loading**: Verify internet connection and Google Fonts access
- **Animations not working**: Check if JavaScript is enabled
- **Mobile menu not working**: Ensure all JavaScript files are loaded

### Performance Optimization
- Compress images before adding
- Minify CSS and JavaScript for production
- Use a CDN for external resources
- Enable browser caching

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio. If you make improvements, consider sharing them back with the community!

## 📞 Support

If you have questions or need help customizing your portfolio:
- Check the code comments for guidance
- Review the CSS variables for styling options
- Test on different devices to ensure responsiveness

---

**Built with ❤️ and lots of coffee** ☕

*This portfolio template is designed to showcase your skills and personality while maintaining professional standards and modern web design principles.*
