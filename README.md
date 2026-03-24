# Pathfinder AI 🚀

A modern, full-stack career guidance platform built with React, Vite, and Tailwind CSS. Navigate your career path with AI-powered insights, real-time tech news, and personalized recommendations.

## 🌟 Features

### 🎯 **Career Guidance Module**
- **AI-Powered Career Analysis**: Intelligent system that analyzes your skills, interests, and education
- **Personalized Recommendations**: Get customized career path suggestions
- **Skill Assessment**: Add and manage your professional skills
- **Real-time Typing Animation**: Dynamic display of career suggestions
- **Dark/Light Mode**: Toggle between themes with persistent storage

### 📊 **Career Dashboard**
- **High-Fidelity UI**: Career DNA dashboard with career progression tracking
- **Visual Analytics**: Beautiful charts and metrics
- **Career Pathways**: Explore different career options
- **Progress Tracking**: Monitor your career development

### 🌌 **Galaxy-Themed Landing Page**
- **Cosmic Design**: Stunning space-themed aesthetics with animated backgrounds
- **Multiple Sections**:
  - Loading Screen with animated rings
  - Hero Section with neon text effects
  - Features Section highlighting AI capabilities
  - Tech News integration with Google News RSS
  - CTA Section with pricing plans
  - Footer with links
- **Framer Motion Animations**: Smooth, performant animations throughout

### 📰 **Live Tech News**
- **Google News RSS Integration**: Real-time technology news feed
- **CORS-Free Fetching**: Uses `api.allorigins.win` proxy
- **XML Parsing**: DOMParser for parsing RSS feeds
- **Automatic Updates**: Refreshes every 5 minutes
- **Responsive Display**: News card integrated into Features section

### 📖 **Academic Roadmap**
- **Multi-Stage Guidance**: Tailored paths for Class 10, 12, Undergraduate, and Postgraduate students
- **Plan A & Plan B Options**: Primary career paths + contingency alternatives for competitive fields
- **Actionable Milestones**: Immediate next steps for each educational stage
- **Career Path Exploration**: 3-4 trending options per stage with descriptions
- **Alternative Routes**: "What if?" toggle showing backup career paths with reasoning tooltips
- **Skill Development**: Specific skills to focus on at each milestone
- **Interactive Tabs**: Smooth transitions between different academic stages
- **Visual Differentiation**: Cyan borders for Plan B mode vs Purple/Pink for Plan A
- **Galaxy Theme Integration**: Glassmorphism cards with neon borders and animations

### 🎨 **Unified Navigation System**
- **Smart Navbar**: Context-aware navigation across all pages
- **Active Page Highlighting**: Visual indicator of current page
- **Mobile Responsive**: Hamburger menu for smaller screens
- **Theme Toggle**: Global dark/light mode switch
- **Smooth Transitions**: Motion animations for all interactions

## 🛠️ **Tech Stack**

| Technology | Purpose |
|-----------|---------|
| **React 18.2.0** | UI framework |
| **Vite 5.4.21** | Build tool & dev server |
| **Tailwind CSS 3.4.1** | Utility-first styling |
| **Framer Motion 10.16.0** | Animation library |
| **Lucide React** | Icon library |
| **Node.js 25.8.1** | Runtime |
| **PostCSS** | CSS processing |

## 📁 **Project Structure**

```
d:\rit2/
├── src/
│   ├── components/
│   │   ├── dashboard/
│   │   │   ├── PathfinderDashboard.jsx
│   │   │   ├── ProgressBar.jsx
│   │   │   ├── CareerCard.jsx
│   │   │   └── MetricsCard.jsx
│   │   ├── landing/
│   │   │   ├── LoadingScreen.jsx
│   │   │   ├── HeroSection.jsx
│   │   │   ├── FeaturesSection.jsx
│   │   │   ├── AcademicGuide.jsx (NEW - Multi-stage academic roadmaps)
│   │   │   ├── CTASection.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── GalaxyBg.jsx (reusable background)
│   │   │   └── TechNews.jsx
│   │   ├── CareerGuidance.jsx
│   │   └── Navbar.jsx
│   ├── pages/
│   │   ├── Landing.jsx
│   │   └── CareerGuidance.jsx
│   ├── data/
│   │   └── mockData.js
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── index.html
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── package.json
└── README.md
```

## 🚀 **Getting Started**

### Prerequisites
- **Node.js**: v18.0.0 or higher
- **npm**: v9.0.0 or higher

### Installation

1. **Clone or navigate to project directory**
```bash
cd d:\rit2
```

2. **Install dependencies**
```bash
npm install
```

3. **Start development server**
```bash
npm run dev
```

The app will be available at `http://localhost:5173` (or next available port)

### Build for Production

```bash
npm run build
```

This creates an optimized production build in the `dist/` directory.

### Preview Production Build

```bash
npm run preview
```

## 📖 **Component Guide**

### **App.jsx** - Main Application Shell
- Central routing component
- Manages page state (Landing, Dashboard, Career Guidance)
- Handles global theme management (Dark/Light mode)
- Integrates navbar across all pages

### **Navbar.jsx** - Unified Navigation
- Smart navigation that adapts to current page
- Theme toggle button
- Mobile-responsive hamburger menu
- Active page highlighting
- Smooth scroll anchors on landing page

### **CareerGuidance.jsx** - AI Career Advisor
- Form validation with real-time error feedback
- Skill management with add/remove functionality
- AI career analysis engine
- Typing animation for results
- localStorage persistence
- Dark/Light mode support

### **Landing Page Components**
- **LoadingScreen.jsx**: Animated intro with spinning rings
- **HeroSection.jsx**: Main hero with gradient text and CTA buttons
- **FeaturesSection.jsx**: Feature grid with AI capability highlights
- **TechNews.jsx**: Live tech news card from Google News RSS
- **CTASection.jsx**: Pricing plans and conversion section
- **GalaxyBg.jsx**: Reusable cosmic background with 6 animation layers
- **Footer.jsx**: Links and contact information

### **PathfinderDashboard.jsx** - Career Dashboard
- Career progression visualization
- Metrics and analytics display
- Career pathway recommendations
- Beautiful card-based layout

## 🎯 **Features In Detail**

### Career Guidance Analysis
The AI analyzes user input based on keywords:
- **Coding/Programming** → Software Developer / AI Engineer
- **Design/UI/UX** → UI/UX Designer
- **Business/Entrepreneur** → Entrepreneur / Business Analyst
- **Marketing** → Digital Marketer
- **Data** → Data Scientist / Analyst
- **Writing/Content** → Content Creator / Technical Writer
- **Finance/Accounting** → Financial Analyst
- **Health/Medical** → Healthcare Professional

### Tech News Integration
- Fetches from: `https://news.google.com/rss/search?q=technology`
- CORS proxy: `https://api.allorigins.win/raw?url=`
- Updates automatically every 5 minutes
- Displays up to 6 latest articles with publication dates
- Click to open articles in new tab

### Theme System
- Persistent storage via localStorage
- Key: `"theme"` (values: "dark" or "light")
- Applied globally across all components
- WCAG-compliant contrast ratios in both modes

### Data Persistence
- Career form data saved to localStorage
- Key: `"careerGuidanceData"`
- Auto-loads on component mount
- Syncs on every form change

## 🎨 **Design System**

### Color Palette
- **Primary**: Purple (#8b5cf6), Pink (#ec4899)
- **Secondary**: Cyan (#06b6d4)
- **Dark Mode**: Slate-900, Slate-800, Slate-700
- **Light Mode**: Gray-50, White

### Typography
- **Font Family**: Poppins, System fonts
- **Headings**: Bold, large sizes (3xl-5xl)
- **Body**: Regular weight, readable sizes

### Spacing
- **Consistent**: 4px base unit (Tailwind default)
- **Padding**: 4px, 8px, 16px, 24px increments
- **Gaps**: 8px-32px for component spacing

## 🔧 **Configuration Files**

### **vite.config.js**
- React fast refresh plugin
- Development server configuration
- Port fallback handling

### **tailwind.config.js**
- Extended color definitions
- Custom animations (galaxy effects)
- Typography scales

### **tailwind.css**
- Custom CSS variables
- Global animations
- Reusable utility classes

## 📊 **Performance Optimizations**

- **Code Splitting**: Component-based lazy loading
- **Memoization**: React.memo for expensive components
- **Lazy Effects**: useEffect cleanup for interval management
- **CSS Optimization**: Tailwind JIT compilation
- **Build Optimization**: Vite minification and chunking

## 🌐 **Browser Support**

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📝 **Usage Examples**

### **Access Landing Page**
```
http://localhost:5173
```
- Scroll through sections
- Click "Career Guidance" to navigate

### **Use Career Guidance Tool**
1. Navigate to Career Guidance page
2. Fill in your details:
   - Full Name
   - Education Level
   - Career Interests (describe what interests you)
   - Skills (add multiple skills with "+" button)
3. Click "Get Career Advice"
4. Wait for AI analysis (2-second animation)
5. View your personalized career recommendation

### **Switch Themes**
- Click the Sun/Moon icon in navbar
- Theme persists across sessions

### **Access Dashboard**
- Click "Dashboard" in navbar
- View career progression metrics

## 🐛 **Troubleshooting**

### Port Already in Use
```bash
# Vite automatically tries next available port
# Check console output for correct port (usually 5174, 5175, 5176...)
```

### Theme Not Persisting
- Clear browser localStorage: `localStorage.clear()`
- Check if "theme" key exists in DevTools

### Tech News Not Loading
- Verify internet connection
- Check if `api.allorigins.win` is accessible
- Try refreshing the page or wait 5 minutes for auto-update

### Forms Not Saving
- Ensure localStorage is not disabled
- Check browser privacy mode settings
- Look for "careerGuidanceData" in localStorage

## 📚 **Key Libraries Documentation**

- **React**: https://react.dev
- **Vite**: https://vitejs.dev
- **Tailwind CSS**: https://tailwindcss.com
- **Framer Motion**: https://www.framer.com/motion/
- **Lucide React**: https://lucide.dev

## 🤝 **Contributing**

To add new features:
1. Create components in appropriate directory
2. Follow existing naming conventions
3. Use Tailwind CSS for styling
4. Implement dark mode support
5. Add error handling and loading states
6. Test responsiveness

## 📄 **File Size**

- Production Build: ~150-200KB (gzipped)
- Node Modules: ~500MB
- Source Code: ~50KB

## 🔐 **Security Considerations**

- Form data stored locally only
- No sensitive data sent to external APIs (RSS proxy is read-only)
- XSS protection via React's built-in escaping
- CORS handled via trusted proxy service

## 📞 **Support**

For issues or questions:
- Check the [Troubleshooting](#-troubleshooting) section
- Review component documentation in code comments
- Check browser console for error messages

## 📅 **Version History**

- **v1.0.0** (March 24, 2026)
  - Initial release
  - Career Guidance module
  - Galaxy-themed landing page
  - Live tech news integration
  - Dark/Light theme support
  - Unified navigation system

## 📜 **License**

This project is built as a demonstration of modern React + Vite development practices.

---

**Built with ❤️ using React, Vite, and Tailwind CSS**

**Last Updated**: March 24, 2026
