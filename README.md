# Rohit Agarwal - Data Engineering Portfolio

A modern, responsive portfolio website showcasing data engineering expertise, projects, and professional experience. Built with HTML, CSS, and JavaScript.

## About

This portfolio belongs to Rohit Agarwal, a S optimized for data engineering professionals
- 📱 Fully responsive (mobile, tablet, desktop)
- ⚡ Smooth scrolling and animations
- 🎯 Interactive navigation with hamburger menu
- 💼 Projects showcase section featuring real data engineering projects
- 📊 Professional experience timeline with career progression
- 🛠️ Skills and technologies display organized by category
- 📧 Contact section with social links
- 🚀 Optimized for GitHub Pages

## Technologies Highlighted

This portfolio showcases expertise in:
- **Cloud Platforms**: Azure, AWS
- **Big Data**: Apache Spark, Kafka, Databricks
- **Databases**: Snowflake, PostgreSQL, MongoDB
- **Orchestration**: Apache Airflow, Azure Data Factory
- **Programming**: Python, SQL, Scala
- **DevOps**: Docker, Kubernetes, CI/CDh hamburger menu
- 💼 Projects showcase section
- 🛠️ Skills and technologies display
- 📧 Contact section with social links
- 🚀 Optimized for GitHub Pages

## Quick Start

### Customize Your Portfolio

1. **Personal Information** - Edit `index.html`:
   - Replace "Your Name" with your actual name
   - Update the hero subtitle with your role/title
   - Change the hero description to match your background
   - Update email addresses and location

2. **Social Links** - Update these links in `index.html`:
   - GitHub: Replace `yourusername` with your GitHub username
   - LinkedIn: Replace `yourprofile` with your LinkedIn profile
   - Twitter: Replace `yourhandle` with your Twitter handle
   - Email: Replace `your.email@example.com` with your actual email

3. **Projects** - Customize the projects section:
   - Edit project titles, descriptions, and technologies
   - Update GitHub repository links
   - Add live demo links
   - Replace project icons or add images

4. **About Section** - Write your own story:
   - Update the about text with your background
   - Add your profile image (replace the placeholder)

5. **Skills** - List your actual skills:
   - Update the skills in each category
   - Add or remove skill categories as needed

## Deploy to GitHub Pages

### Method 1: Using GitHub Web Interface

1. Create a new repository on GitHub named `rohitagarwal0597.github.io`
2. Upload all files to the repository
3. Go to Settings → Pages
4. Select "main" branch as source
5. Your site will be published at `https://rohitagarwal0597.github.io`

### Method 2: Using Git Command Line

```bash
# Initialize git repository
git init

# Add all files
git add .

# Commit changes
git commit -m "Initial data engineering portfolio website"

# Add remote repository
git remote add origin https://github.com/rohitagarwal0597/rohitagarwal0597.github.io.git

# Push to GitHub
git branch -M main
git push -u origin main
```

### Method 3: Deploy to a Project Repository

If you want to deploy to a project repository (e.g., `https://rohitagarwal0597.github.io/portfolio`):

1. Create a new repository (any name, e.g., "portfolio")
2. Push your code to the repository
3. Go to Settings → Pages
4. Select "main" branch as source
5. Your site will be at `https://yourusername.github.io/repository-name`

## File Structure

```
portfolio/
│
├── index.html          # Main HTML file with all sections
├── style.css           # Stylesheet with responsive design
├── script.js           # JavaScript for interactivity
└── README.md          # This documentation

## Content Included

### Sections
- **Hero**: Introduction with name, title, and call-to-action
- **About**: Professional background and journey
- **Experience**: Timeline of career progression (Microsoft, Informatica, ASU)
- **Projects**: Showcase of data engineering projects
  - Cloud Data Lake Migration
  - Real-Time Streaming Pipeline
  - Multi-Cloud ETL Framework
- **Skills**: Organized by categories
  - Programming & Scripting
  - Cloud Platforms
  - Big Data & Streaming
  - Databases & Warehouses
  - Orchestration & ETL
  - Tools & DevOps
- **Contact**: Email and location with social links
```

## Customization Tips

### Change Color Scheme

Edit the CSS variables in `style.css`:

```css
:root {
    --primary-color: #0a66c2;      /* Main accent color */
    --secondary-color: #00d4ff;    /* Highlight color */
    --dark-bg: #0a192f;           /* Background color */
    --light-bg: #112240;          /* Section background */
    --text-color: #8892b0;        /* Body text */
}
```

### Add Profile Image

Replace the placeholder in the About section:

```html
<div class="about-image">
    <img src="your-image.jpg" alt="Your Name">
</div>
```

Add this CSS:

```css
.about-image img {
    width: 250px;
    height: 250px;
    border-radius: 50%;
    object-fit: cover;
    border: 3px solid var(--secondary-color);
}
```

### Add Project Images

Replace the icon placeholder in project cards:

```html
<div class="project-image">
    <img src="project-screenshot.jpg" alt="Project Name">
</div>
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Technologies Used
For any questions or issues:
- Email: agarwal.rohit0597@gmail.com
- LinkedIn: [Rohit Agarwal](https://www.linkedin.com/in/rohit-agarwal-711b82111/)
- GitHub: [@rohitagarwal0597](https://github.com/rohitagarwal0597)

---

**Built with ❤️ by Rohit Agarwal | Senior Data Engineering Lead
- Optimize images before uploading
- Use WebP format for better compression
- Minify CSS and JavaScript for production
- Enable caching in GitHub Pages

## License

Free to use for personal and commercial projects.

## Support

If you encounter any issues or have questions:
- Check GitHub Pages documentation
- Review browser console for errors
- Ensure all links are updated correctly

---

**Made with ❤️ for developers by developers**
