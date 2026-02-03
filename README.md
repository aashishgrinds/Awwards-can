# GSAP Awwwards Website

A modern, animated website built with React, GSAP, and Tailwind CSS, inspired by Awwwards-winning designs. This project showcases smooth scrolling animations, interactive components, and responsive design.

## 🚀 Features

- **Smooth Scrolling**: Implemented with GSAP ScrollSmoother for buttery-smooth page transitions
- **Rich Animations**: GSAP-powered animations throughout the site
- **Responsive Design**: Fully responsive layout using Tailwind CSS
- **Modern React**: Built with React 19 and modern hooks
- **Component Architecture**: Clean, modular component structure
- **Interactive Sections**: Multiple animated sections including hero, testimonials, and more

## 🛠️ Tech Stack

- **Frontend**: React 19.1.0
- **Animation Library**: GSAP 3.13.0 with React integration
- **Styling**: Tailwind CSS 4.1.8
- **Build Tool**: Vite 6.3.5
- **Package Manager**: npm
- **Linting**: ESLint with React plugins

## 📦 Installation

1. Clone the repository:

```bash
git clone https://github.com/aashishgrinds/Awwwards-can
cd Awwwards-can
```

2. Install dependencies:

```bash
npm install
```

3. Start the development server:

```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

## 🎯 Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build for production
- `npm run preview` - Preview the production build
- `npm run lint` - Run ESLint to check for code issues

## 📁 Project Structure

```
src/
├── components/          # Reusable React components
│   └── NavBar.jsx       # Navigation component
├── sections/            # Page sections
│   ├── HeroSection.jsx
│   ├── MessageSection.jsx
│   ├── FlavorSection.jsx
│   ├── NutritionSection.jsx
│   ├── BenefitSection.jsx
│   ├── TestimonialSection.jsx
│   └── FooterSection.jsx
├── constants/           # Project constants
├── App.jsx             # Main application component
├── main.jsx           # Application entry point
└── index.css          # Global styles
```

## 🎨 Key Features

### Animation Highlights

- **Scroll-triggered animations** that activate as users scroll
- **Smooth scrolling** with configurable easing
- **Parallax effects** and scroll-based transformations
- **Interactive hover states** and micro-interactions

### Sections

- **Hero Section**: Eye-catching landing animation
- **Message Section**: Content with animated reveals
- **Flavor Section**: Interactive product showcase
- **Nutrition Section**: Informative content with smooth transitions
- **Benefit Section**: Feature highlights with animated cards
- **Testimonial Section**: Customer reviews with carousel functionality
- **Footer Section**: Comprehensive site navigation and information

## 🙏 Acknowledgments

- [GSAP](https://greensock.com/gsap/) - For the amazing animation library
- [Awwwards](https://www.awwwards.com/) - For design inspiration
- [Tailwind CSS](https://tailwindcss.com/) - For the utility-first CSS framework
- [Vite](https://vitejs.dev/) - For the fast build tool
