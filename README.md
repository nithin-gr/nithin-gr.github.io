# Personal Portfolio Website

A modern, minimalist personal portfolio website designed to showcase your skills, experience, projects, and blog posts. Perfect for catching the attention of FAANG recruiters and other tech companies.

## Features

- **Modern Minimalist Design** - Clean, professional layout with smooth animations
- **Fully Responsive** - Works seamlessly on desktop, tablet, and mobile devices
- **Sections Include:**
  - Hero/Introduction
  - About Me
  - Work Experience
  - Featured Projects
  - Education & Certifications
  - Skills & Technologies
  - Blog Posts
  - Contact Form
- **Interactive Elements** - Smooth scrolling, animated counters, and intersection observers
- **Performance Optimized** - Fast loading with minimal dependencies
- **SEO Friendly** - Proper meta tags and semantic HTML
- **Accessible** - Keyboard navigation support and ARIA labels

## Live Demo

Once deployed, your website will be live at: `https://yourusername.github.io`

## Quick Start

### 1. Clone or Download

If you haven't already, save all the files in a directory:
```
GithubioBioPage/
├── index.html
├── styles.css
├── script.js
└── README.md
```

### 2. Customize Your Content

Open `index.html` and replace the placeholder content with your information:

#### Update Meta Information
```html
<title>Your Name | Software Engineer</title>
<meta name="description" content="Your custom description">
```

#### Update Hero Section
- Replace `Your Name` with your actual name
- Update the title (e.g., "Full Stack Software Engineer")
- Modify the description
- Update social media links (GitHub, LinkedIn, Twitter, Email)

#### Update About Section
- Customize the about text
- Update the statistics (years, projects, lines of code)

#### Update Experience Section
- Replace placeholder job titles, companies, dates
- Add your actual responsibilities and achievements
- Update technology tags

#### Update Projects Section
- Replace project titles and descriptions
- Add your GitHub repository links
- Update demo links
- Modify technology tags

#### Update Education Section
- Add your degrees, universities, and dates
- Update GPA and highlights
- Modify certifications

#### Update Skills Section
- Add/remove programming languages
- Update frameworks and tools
- Customize based on your tech stack

#### Update Blog Section
- Add your actual blog posts
- Update dates and descriptions
- Link to your blog articles

#### Update Contact Section
- Replace email address
- Update phone number
- Update location
- Customize contact form

## Deploying to GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon in the top right and select "New repository"
3. Name your repository: `yourusername.github.io` (replace `yourusername` with your actual GitHub username)
4. Make sure it's set to **Public**
5. Click "Create repository"

### Step 2: Upload Your Files

#### Option A: Using Git Command Line

```bash
# Navigate to your project directory
cd C:\Projects\GithubioBioPage

# Initialize git repository
git init

# Add all files
git add .

# Commit your changes
git commit -m "Initial commit - Personal portfolio website"

# Add your GitHub repository as remote
git remote add origin https://github.com/yourusername/yourusername.github.io.git

# Push to GitHub
git branch -M main
git push -u origin main
```

#### Option B: Using GitHub Desktop

1. Download and install [GitHub Desktop](https://desktop.github.com/)
2. Open GitHub Desktop and sign in
3. Click "Add" → "Add Existing Repository"
4. Select your `GithubioBioPage` folder
5. Click "Publish repository"
6. Make sure the name is `yourusername.github.io`
7. Click "Publish Repository"

#### Option C: Using GitHub Web Interface

1. Go to your repository on GitHub
2. Click "uploading an existing file"
3. Drag and drop all your files (`index.html`, `styles.css`, `script.js`)
4. Click "Commit changes"

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click on "Settings"
3. Scroll down to "Pages" in the left sidebar
4. Under "Source", select "main" branch
5. Click "Save"
6. Your site will be published at `https://yourusername.github.io`

**Note:** It may take a few minutes for your site to become available.

## Advanced Customization

### Changing Colors

Edit the CSS variables in `styles.css`:

```css
:root {
    --primary-color: #2563eb;      /* Main brand color */
    --primary-dark: #1e40af;       /* Darker shade */
    --primary-light: #3b82f6;      /* Lighter shade */
    --text-primary: #0f172a;       /* Main text color */
    --bg-primary: #ffffff;         /* Background color */
}
```

### Adding Your Own Images

1. Create an `images` folder in your project
2. Add your images
3. Replace the SVG placeholders in project cards:

```html
<div class="project-image">
    <img src="images/project1.jpg" alt="Project Name">
</div>
```

4. Uncomment the lazy loading code in `script.js`

### Enabling Dark Mode

Uncomment the dark mode code in `script.js`:

```javascript
// Uncomment to enable dark mode
initDarkMode();
```

Then add these CSS variables for dark mode in `styles.css`:

```css
[data-theme="dark"] {
    --primary-color: #3b82f6;
    --text-primary: #f1f5f9;
    --text-secondary: #cbd5e1;
    --bg-primary: #0f172a;
    --bg-secondary: #1e293b;
    --border-color: #334155;
}
```

### Connecting the Contact Form

The contact form currently shows a success message but doesn't send emails. To make it functional:

#### Option 1: FormSpree (Recommended - Free)

1. Go to [formspree.io](https://formspree.io)
2. Sign up for a free account
3. Create a new form
4. Update the form in `index.html`:

```html
<form class="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
    <!-- form fields -->
</form>
```

#### Option 2: EmailJS

1. Sign up at [emailjs.com](https://www.emailjs.com/)
2. Follow their integration guide
3. Update `script.js` with EmailJS code

#### Option 3: Netlify Forms

If you deploy to Netlify instead of GitHub Pages:

```html
<form class="contact-form" name="contact" method="POST" data-netlify="true">
    <!-- form fields -->
</form>
```

### Adding a Custom Domain

1. Buy a domain from a registrar (Namecheap, GoDaddy, etc.)
2. In your repository, create a file named `CNAME` (no extension)
3. Add your domain: `www.yourname.com`
4. Update DNS settings at your registrar:
   - Add A records pointing to GitHub's IPs:
     - 185.199.108.153
     - 185.199.109.153
     - 185.199.110.153
     - 185.199.111.153
   - Add CNAME record: `www` → `yourusername.github.io`

## Adding Google Analytics

1. Sign up for [Google Analytics](https://analytics.google.com)
2. Get your tracking ID
3. Add before `</head>` in `index.html`:

```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

## Performance Tips

1. **Optimize Images** - Use tools like TinyPNG or Squoosh to compress images
2. **Enable Caching** - GitHub Pages automatically handles this
3. **Minify CSS/JS** - Use tools like CSSMinifier or UglifyJS for production
4. **Use WebP Format** - For better image compression
5. **Lazy Load Images** - Already implemented in `script.js`

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## File Structure

```
GithubioBioPage/
│
├── index.html          # Main HTML structure
├── styles.css          # All styling and responsive design
├── script.js           # Interactive features and animations
├── README.md           # Documentation (this file)
│
└── (optional folders)
    ├── images/         # Your project images and photos
    ├── docs/           # Blog posts or documentation
    └── assets/         # Additional assets (fonts, icons, etc.)
```

## Troubleshooting

### Site not loading after deployment
- Wait 5-10 minutes after initial deployment
- Check that repository name is exactly `yourusername.github.io`
- Ensure GitHub Pages is enabled in repository settings

### Changes not showing up
- Clear browser cache (Ctrl + F5)
- Wait a few minutes for GitHub to rebuild
- Check that you committed and pushed all changes

### Mobile menu not working
- Ensure `script.js` is properly linked
- Check browser console for JavaScript errors
- Verify all three files are in the same directory

### Form not submitting
- The default form shows a success message but doesn't send emails
- Follow the "Connecting the Contact Form" section above

## Updating Your Portfolio

To update your portfolio:

1. Edit the files locally
2. Test changes by opening `index.html` in a browser
3. Commit and push changes:

```bash
git add .
git commit -m "Update projects section"
git push
```

## License

This project is free to use for personal portfolios. Feel free to customize and make it your own!

## Support

If you encounter any issues:
1. Check this README for solutions
2. Verify all files are properly uploaded
3. Check browser console for errors (F12)
4. Ensure GitHub Pages is enabled in repository settings

## Next Steps

After deploying your website:

1. ✅ Share it on your LinkedIn profile
2. ✅ Add it to your resume
3. ✅ Include it in job applications
4. ✅ Share it on Twitter/X
5. ✅ Submit to portfolio showcase websites
6. ✅ Keep it updated with new projects and blog posts
7. ✅ Monitor with Google Analytics
8. ✅ Regularly update content to keep it fresh

---

**Good luck with your job search! Your professional portfolio is now ready to impress FAANG recruiters! 🚀**
