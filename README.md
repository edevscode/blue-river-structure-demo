# Blue River Structure Demo

A clean, scalable React application demonstrating best practices for multi-site frontend architecture with centralized styling and responsive design.

## Project Structure

```
blue-river-structure-demo/
├── public/                 # Static assets
├── src/
│   ├── components/         # Reusable UI components
│   │   ├── Footer.jsx      # Footer component
│   │   ├── Layout.jsx      # Main layout wrapper
│   │   └── NavBar.jsx      # Navigation bar with hamburger menu
│   ├── pages/              # Page components
│   │   ├── About.jsx       # About page
│   │   └── Homepage.jsx    # Homepage
│   ├── routes/             # Routing configuration
│   │   └── AppRoutes.jsx   # React Router setup
│   ├── styles/             # Centralized styling
│   │   └── global.css      # Global styles and responsive design
│   ├── App.jsx             # Main app component
│   ├── main.jsx            # Application entry point
│   └── index.css           # Legacy file (replaced by global.css)
├── package.json            # Dependencies and scripts
└── vite.config.js          # Vite configuration
```

## Why Layout is Separated

### **Component Isolation**
- **Layout.jsx** serves as a wrapper that provides consistent structure across all pages
- Separates navigation, footer, and main content areas from individual page logic
- Enables easy maintenance of global layout changes

### **Benefits:**
- **Consistency:** All pages share the same header, navigation, and footer
- **Maintainability:** Update layout once, affects all pages
- **Reusability:** Layout can be reused across different sections or micro-frontends
- **Separation of Concerns:** Page components focus on content, layout handles structure
- **Performance:** Layout components are optimized and cached

### **Architecture Pattern:**
```
Layout (Wrapper)
├── NavBar (Navigation)
├── Main Content (Page-specific)
└── Footer (Common footer)
```

## How to Add New Pages

### **Step 1: Create Page Component**
Create a new file in `src/pages/`:

```jsx
// src/pages/NewPage.jsx
import React from 'react'

function NewPage() {
  return (
    <div className="page-container">
      <h1 className="page-title">New Page Title</h1>
      <p className="page-description">
        Your page content goes here.
      </p>
    </div>
  )
}

export default NewPage
```

### **Step 2: Add Route**
Update `src/routes/AppRoutes.jsx`:

```jsx
import NewPage from '../pages/NewPage.jsx'

// Add to Routes component:
<Route path="/new-page" element={<NewPage />} />
```

### **Step 3: Add Navigation Link**
Update `src/components/NavBar.jsx`:

```jsx
<Link 
  to="/new-page" 
  className={`navbar-link ${isActive('/new-page') ? 'active' : ''}`}
  onClick={closeMenu}
>
  New Page
</Link>
```

### **Styling Guidelines:**
- Use `.page-container` for full-page centering
- Use `.page-title` for main headings
- Use `.page-description` for content text
- All styles are responsive by default

## How Routing Works

### **React Router Setup**
The application uses `react-router-dom` for client-side routing:

```jsx
// src/routes/AppRoutes.jsx
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom'
import Layout from '../components/Layout.jsx'
import Homepage from '../pages/Homepage.jsx'
import About from '../pages/About.jsx'

function AppRoutes() {
  return (
    <Router>
      <Layout>
        <Routes>
          <Route path="/" element={<Homepage />} />
          <Route path="/about" element={<About />} />
        </Routes>
      </Layout>
    </Router>
  )
}
```

### **Route Structure:**
- **Router:** Wraps the entire application with routing context
- **Layout:** Provides consistent structure (navbar, content, footer)
- **Routes:** Defines URL-to-component mappings
- **Route:** Individual route definitions

### **Navigation Features:**
- **Active State:** Current page is highlighted in navbar
- **Responsive Menu:** Hamburger menu on mobile devices
- **Smooth Transitions:** CSS transitions for menu interactions
- **Route Detection:** Uses `useLocation` hook for active state

### **URL Mapping:**
- `/` → Homepage
- `/about` → About page
- `/new-page` → New page (example)

## How to Deploy

### **Development**
```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Application runs on: http://localhost:5173
```

### **Production Build**
```bash
# Build for production
npm run build

# Preview production build
npm run preview
```

### **Deployment Options**

#### **1. Static Hosting (Recommended)**
Perfect for Netlify, Vercel, GitHub Pages, or any static hosting:

```bash
# Build the application
npm run build

# Deploy the 'dist' folder to your hosting provider
```

**Netlify:**
- Connect your GitHub repository
- Build command: `npm run build`
- Publish directory: `dist`

**Vercel:**
- Import your GitHub repository
- Vercel automatically detects Vite configuration

**GitHub Pages:**
```bash
# Install gh-pages
npm install --save-dev gh-pages

# Add to package.json scripts:
"deploy": "npm run build && gh-pages -d dist"

# Deploy
npm run deploy
```

#### **2. Traditional Hosting**
For Apache/Nginx servers:

```bash
# Build the application
npm run build

# Copy 'dist' folder contents to your web server
```

**Apache Configuration:**
```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>
```

**Nginx Configuration:**
```nginx
location / {
  try_files $uri $uri/ /index.html;
}
```

#### **3. Docker Deployment**
```dockerfile
# Dockerfile
FROM node:18-alpine as build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### **Environment Variables**
Create `.env.production` for production settings:
```env
VITE_API_URL=https://your-api.com
VITE_APP_TITLE=Your App Name
```

### **Performance Optimization**
- **Code Splitting:** Automatic with Vite
- **Tree Shaking:** Removes unused code
- **Minification:** Built-in optimization
- **Asset Optimization:** Images and fonts optimized

## Styling System

### **Global CSS Architecture**
- **Centralized:** All styles in `src/styles/global.css`
- **CSS Variables:** Consistent theming with custom properties
- **Responsive Design:** Mobile-first approach with fluid typography
- **Component Classes:** Semantic class names for maintainability

### **Key Features**
- **No Inline Styles:** All styling moved to CSS classes
- **Responsive Typography:** Uses `clamp()` for fluid font sizes
- **Color System:** Consistent color variables
- **Breakpoints:** Tablet (768px) and Mobile (480px)

## Development Guidelines

### **Best Practices**
1. **Component Structure:** Keep components focused and reusable
2. **Styling:** Use global CSS classes, avoid inline styles
3. **Routing:** Keep routes in centralized configuration
4. **Responsive:** Design mobile-first
5. **Accessibility:** Include proper ARIA labels and semantic HTML

### **Adding Features**
1. Create components in appropriate folders
2. Add routes to `AppRoutes.jsx`
3. Update navigation if needed
4. Add styles to `global.css`
5. Test responsive behavior

## Responsive Features

- **Hamburger Menu:** Mobile navigation with smooth animations
- **Fluid Typography:** Text scales with viewport size
- **Flexible Layouts:** Content adapts to screen size
- **Touch-Friendly:** Appropriate tap targets for mobile

## Maintenance

- **Dependencies:** Update regularly with `npm update`
- **Build:** Test production builds before deployment
- **Performance:** Monitor bundle size and loading times
- **Accessibility:** Test with screen readers and keyboard navigation

---

**Built with:** React 18, Vite, React Router, CSS3
**Browser Support:** Modern browsers (Chrome, Firefox, Safari, Edge)
**License:** MIT