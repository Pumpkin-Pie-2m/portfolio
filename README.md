# Portfolio Website

![Portfolio Preview](./img/Developer.jpeg)

A modern, responsive personal portfolio website built with HTML, CSS, JavaScript, and Bootstrap. Showcases projects, skills, and provides a way for visitors to get in touch.

## 👨‍💻 About

**Portfolio of:** Pumpkin.Pie (Mohammed Othman)  
**Student at:** Zagazig University  
**Major:** Physics & Computer Science

> "Merging logical precision with creative interface design."

This portfolio demonstrates the ability to create clean, user-centric web experiences while bridging the gap between complex theory and practical application.

## 🚀 Features

- **Responsive Design** - Fully optimized for all screen sizes (mobile, tablet, desktop)
- **Smooth Scrolling** - Seamless navigation between sections
- **Animated Elements** - Smooth entrance animations using AOS (Animate On Scroll)
- **Project Carousel** - Interactive project showcase using Swiper.js
- **Contact Form** - Functional contact form integrated with Formspree
- **Social Media Links** - Direct links to Instagram, Facebook, LinkedIn, and WhatsApp
- **Modern UI** - Clean, professional design with custom styling

## 🛠️ Technologies Used

| Category | Technologies |
|:---|:---|
| **Frontend** | HTML5, CSS3, JavaScript |
| **Frameworks** | Bootstrap 5 |
| **Libraries** | Swiper.js, AOS Animation |
| **Fonts** | IBM Plex Mono, Raleway |
| **Icons** | Font Awesome 6 |

## 📂 Project Structure

```
Portfolio/
├── index.html          # Main HTML file
├── css/
│   ├── style.css       # Custom styles
│   ├── bootstrap.css   # Bootstrap framework
│   └── all.min.css     # Font Awesome icons
├── js/
│   ├── script.js       # Custom JavaScript
│   └── bootstrap.bundle.js  # Bootstrap JS
├── img/
│   ├── Developer.jpeg   # Profile image
│   ├── about-us.jpg    # About section image
│   ├── portfolio.png   # Project thumbnail
│   ├── e-commerce.png  # Project thumbnail
│   └── property.png    # Project thumbnail
├── favicon/
│   ├── favicon.ico
│   ├── favicon-96x96.png
│   ├── apple-touch-icon.png
│   └── site.webmanifest
└── webfonts/           # Font Awesome font files
```

## 📱 Sections

### 1. Home / Hero
- Personalized greeting with developer name
- Brief bio describing the developer
- Call-to-action button
- Profile image with hover effects

### 2. About
- Mission statement and approach
- Core values: Innovation & Reliability
- Description of focus on clean code, scalable architecture, and user-centric design

### 3. Recent Work (Projects)
Showcase of three key projects:

| Project | Description | Category |
|---------|-------------|----------|
| **Portfolio Website** | A responsive personal portfolio | Web Development |
| **E-Commerce Platform** | Modern e-commerce with cart and checkout | Web Application |
| **PropertyFinder** | Real estate search platform | Real Estate |

### 4. Get In Touch
- Contact form with validation (Name, Email, Subject, Message)
- Social media links (Instagram, Facebook, LinkedIn, WhatsApp)
- Integrated with Formspree for form handling

## 🔗 Live Demo

- **Portfolio:** [https://pumpkin-pie-2m.github.io/portfolio/](https://pumpkin-pie-2m.github.io/portfolio/)
- **E-Commerce:** [https://pumpkin-pie-2m.github.io/e_commerce/](https://pumpkin-pie-2m.github.io/e_commerce/)
- **PropertyFinder:** [https://pumpkin-pie-2m.github.io/propertyfinder/](https://pumpkin-pie-2m.github.io/propertyfinder/)

## 💻 How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/pumpkin-pie-2m/portfolio.git
   ```

2. **Navigate to the project folder:**
   ```bash
   cd portfolio
   ```

3. **Open in browser:**
   - Simply double-click `index.html`
   - Or use a local server (recommended for best experience)

   Using Python:
   ```bash
   python -m http.server 8000
   ```
   Then visit `http://localhost:8000`

   Using VS Code:
   - Install "Live Server" extension
   - Right-click `index.html` → "Open with Live Server"

## ⚙️ Customization

### Changing Profile Info
Edit the Home section in `index.html`:
```html
<h1 class="Raleway display-4 display-md-2 fw-bolder">Your Name</h1>
<p>Your professional description here.</p>
```

### Changing Projects
Modify the project cards in the `#recent-work` section of `index.html`:
```html
<div class="card">
  <img src="./img/your-project.png" class="card-img-top" alt="Project Name" />
  <div class="card-body">
    <h3>Project Title</h3>
    <p>Project description</p>
    <a href="https://your-project-link.com" class="btn">View Project</a>
  </div>
</div>
```

### Updating Contact Form
To receive emails from the contact form:
1. Go to [Formspree](https://formspree.io/)
2. Create a new form
3. Replace the form action URL in `index.html`:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

### Changing Colors
Edit the CSS variables in `css/style.css` or override in the same file:
```css
:root {
  --primary-color: #005a5a;
  --secondary-color: #001f3f;
  --accent-color: #28a745;
}
```

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for more details. 

*Note: The personal branding, images, and specific project content remain the intellectual property of Mohammed Othman.*

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. If you have a suggestion that would make this better, please fork the repo and create a pull request.

1. **Fork** the Project
2. **Create** your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your Changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the Branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

## 📧 Contact

- **GitHub:** [pumpkin-pie-2m](https://github.com/pumpkin-pie-2m)
- **Email:** [pumpkin.pie.2m@gmail.com](mailto:pumpkin.pie.2m@gmail.com)

---

Made with ❤️ by Pumpkin.Pie