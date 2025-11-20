# Portfolio Website - Super Design

A stunning, modern portfolio website with beautiful animations, responsive design, and interactive features.

## Features

### Design Elements
- **Modern Gradient Theme** - Beautiful color gradients throughout the site
- **Smooth Animations** - Floating cards, fade-ins, and scroll-triggered animations
- **Glassmorphism Effects** - Modern frosted glass aesthetic
- **Responsive Design** - Fully optimized for all devices (mobile, tablet, desktop)
- **Professional Typography** - Using Google Fonts (Poppins & Playfair Display)

### Interactive Features
- **Typing Effect** - Dynamic hero section with auto-typing text
- **Smooth Scrolling** - Elegant navigation between sections
- **Scroll Reveal Animations** - Elements animate into view as you scroll
- **Mobile Menu** - Hamburger menu for mobile devices
- **Animated Statistics** - Counter animation for stats section
- **Skill Progress Bars** - Animated progress indicators
- **Parallax Effect** - Interactive floating cards in hero section
- **Back to Top Button** - Quick navigation to top of page
- **Active Nav Links** - Navigation highlights based on scroll position

### Sections
1. **Hero** - Eye-catching landing section with floating animated cards
2. **About** - Personal introduction with animated statistics
3. **Skills** - Showcase your expertise with progress bars
4. **Projects** - Display your portfolio work with hover effects
5. **Contact** - Contact form and social media links

## Quick Start

1. **Open the website** - Simply open `index.html` in your web browser
2. **Customize content** - Edit the HTML to add your personal information
3. **Adjust colors** - Modify CSS variables in `styles.css` for custom theme
4. **Deploy** - Host on GitHub Pages, Netlify, Vercel, or any web hosting

## Customization Guide

### Change Your Information

Edit `index.html` and update:
- **Line 45**: Your name
- **Line 84**: About me text
- **Lines 104-114**: Your statistics
- **Lines 127-157**: Your skills
- **Lines 167-235**: Your projects
- **Lines 255-272**: Your contact information

### Change Color Scheme

Edit `styles.css` variables (lines 2-11):
```css
:root {
    --primary-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    --secondary-gradient: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
    --accent-gradient: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
}
```

### Modify Typing Effect

Edit `script.js` (lines 37-42) to change the rotating text:
```javascript
const textArray = [
    'Your Title 1',
    'Your Title 2',
    'Your Title 3'
];
```

### Add Your Projects

In `index.html`, find the Projects section (around line 167) and add new project cards:
```html
<div class="project-card">
    <div class="project-image">
        <div class="project-overlay">
            <a href="YOUR_PROJECT_URL" class="project-link">View Project</a>
        </div>
    </div>
    <div class="project-info">
        <h3>Project Name</h3>
        <p>Project description</p>
        <div class="project-tags">
            <span class="tag">Tech 1</span>
            <span class="tag">Tech 2</span>
        </div>
    </div>
</div>
```

## File Structure

```
portfolio/
│
├── index.html      # Main HTML structure
├── styles.css      # All styling and animations
├── script.js       # Interactive features and animations
└── README.md       # This file
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Technologies Used

- HTML5 - Semantic markup
- CSS3 - Modern styling, animations, flexbox, grid
- JavaScript (Vanilla) - No dependencies or frameworks
- Google Fonts - Typography

## Performance Features

- Intersection Observer API for efficient scroll animations
- Optimized animations using CSS transforms
- Minimal JavaScript for fast loading
- No external dependencies

## Deployment

### GitHub Pages
1. Push code to GitHub repository
2. Go to Settings > Pages
3. Select branch and save
4. Your site will be live at `https://yourusername.github.io/repository-name`

### Netlify
1. Drag and drop the folder to Netlify
2. Or connect your GitHub repository
3. Deploy automatically

### Vercel
1. Import your GitHub repository
2. Deploy with one click

## Customization Tips

1. **Add Images**: Replace the SVG placeholder in the About section with your photo
2. **Project Screenshots**: Add background images to `.project-image` in CSS
3. **Social Links**: Update the href attributes in the social links section
4. **Contact Form**: Connect to a backend service like Formspree or EmailJS for form submissions
5. **Favicon**: Add a favicon in the `<head>` section of index.html

## License

Feel free to use this template for your personal portfolio!

## Support

For questions or issues, feel free to customize and modify as needed.

---

**Built with passion and modern web technologies**
