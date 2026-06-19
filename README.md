# EduTechEvent Frontend

A modern React-based frontend application for discovering, creating, and registering for educational and technology events.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [Project Structure](#project-structure)
- [Development](#development)
- [Building for Production](#building-for-production)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)

## ✨ Features

- 🔐 **User Authentication**: Secure login and registration with JWT tokens
- 🎯 **Event Discovery**: Browse and search events with advanced filters
- 📝 **Event Creation**: Create and manage your own events
- 📋 **Event Registration**: Register for events and manage registrations
- 🏷️ **Categories**: Filter events by category
- 💾 **State Management**: Persistent user authentication with Zustand
- 🎨 **Modern UI**: Beautiful, responsive design with Tailwind CSS
- ⚡ **Performance**: Optimized with React Query for efficient data fetching
- 📱 **Responsive Design**: Mobile-friendly interface
- ✅ **Form Validation**: Robust form validation with React Hook Form and Zod

## 🛠️ Tech Stack

- **Frontend Framework**: React 18.x
- **Build Tool**: Vite
- **Language**: TypeScript 5.x
- **Styling**: Tailwind CSS 3.x
- **State Management**: Zustand
- **Data Fetching**: TanStack React Query
- **Form Management**: React Hook Form
- **Routing**: React Router v6
- **HTTP Client**: Axios
- **Validation**: Zod
- **Icons**: Lucide React
- **Date Utilities**: date-fns

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js**: 18.x or higher ([Download](https://nodejs.org/))
- **npm**: 9.x or higher (comes with Node.js)
- **Backend API**: Running on `http://localhost:3000` (or update configuration)

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/edutechevent-frontend.git
cd edutechevent-frontend
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Create Environment File

```bash
cp .env.example .env.local
```

## ⚙️ Environment Configuration

Edit the `.env.local` file with appropriate values:

```env
# API Configuration
VITE_API_URL=http://localhost:3000/api
VITE_APP_NAME=EduTechEvent
VITE_APP_VERSION=1.0.0

# Feature Flags
VITE_ENABLE_ANALYTICS=false
VITE_ENABLE_NOTIFICATIONS=true

# Development
VITE_DEBUG=false
```

### Environment Variables Explanation

| Variable | Description | Default |
|----------|-------------|---------|
| `VITE_API_URL` | Backend API base URL | http://localhost:3000/api |
| `VITE_APP_NAME` | Application name | EduTechEvent |
| `VITE_DEBUG` | Enable debug mode | false |
| `VITE_ENABLE_ANALYTICS` | Enable analytics tracking | false |

**Note**: Vite uses `VITE_` prefix for public environment variables. Variables will be accessible via `import.meta.env.VITE_*`

## ▶️ Running the Application

### Development Server

Start the development server with hot module replacement:

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### Preview Production Build

Build and preview the optimized production build:

```bash
npm run build
npm run preview
```

## 📁 Project Structure

```
src/
├── main.tsx                   # Application entry point
├── App.tsx                    # Root component
├── index.css                  # Global styles
├── components/                # Reusable components
│   ├── events/
│   │   ├── EventCard.tsx      # Event display card
│   │   └── EventFiltersPanel.tsx # Event filters
│   ├── layout/
│   │   ├── Layout.tsx         # Main layout wrapper
│   │   ├── Navbar.tsx         # Navigation bar
│   │   ├── Footer.tsx         # Footer component
│   │   └── ProtectedRoute.tsx # Protected route guard
│   └── ui/
│       └── index.tsx          # UI utility components
├── pages/
│   ├── HomePage.tsx           # Landing page
│   ├── LoginPage.tsx          # User login
│   ├── RegisterPage.tsx       # User registration
│   ├── EventsPage.tsx         # Events listing
│   ├── EventDetailPage.tsx    # Single event details
│   ├── CreateEventPage.tsx    # Create new event
│   └── DashboardPage.tsx      # User dashboard
├── hooks/
│   └── useApi.ts              # Custom API hook
├── lib/
│   └── api.ts                 # API client setup
├── store/
│   └── authStore.ts           # Zustand auth store
└── types/
    └── index.ts               # TypeScript types
```

## 🔧 Development

### Code Structure Guidelines

- **Components**: Keep components focused and single-responsibility
- **Hooks**: Custom hooks in `/hooks` directory
- **Types**: All TypeScript types in `/types/index.ts`
- **API**: Centralized API client in `/lib/api.ts`
- **State**: Global state in `/store` using Zustand

### Development Scripts

```bash
npm run dev           # Start dev server
npm run build         # Build for production
npm run preview       # Preview production build
npm run lint          # Run ESLint
npm run format        # Format code with Prettier
npm run type-check    # Run TypeScript check
```

### Hot Module Replacement (HMR)

Changes to components automatically refresh without losing state (via Vite HMR).

### Debugging

Use React Developer Tools and Redux DevTools:

```bash
# React DevTools
https://chrome.google.com/webstore/detail/react-developer-tools/

# Redux DevTools (for Zustand inspection)
https://redux-devtools-extension.com/
```

## 🏗️ Building for Production

### Build Optimized Bundle

```bash
npm run build
```

This creates an optimized production build in the `dist/` directory.

### Build Analysis

```bash
# Install bundle analyzer
npm install -D vite-plugin-visualizer

# Add to vite.config.ts and run build
npm run build
```

## 🚀 Deployment

### Vercel (Recommended)

```bash
npm i -g vercel
vercel
```

**Vercel Environment Variables:**
```
VITE_API_URL=https://api.yourdomain.com/api
```

### Netlify

```bash
# Install Netlify CLI
npm install -g netlify-cli

# Deploy
netlify deploy --prod --dir=dist
```

**Create `netlify.toml`:**
```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### GitHub Pages

```bash
npm run build
# Deploy dist/ folder to gh-pages branch
```

### Docker

**Create `Dockerfile`:**
```dockerfile
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM node:18-alpine
RUN npm install -g serve
WORKDIR /app
COPY --from=build /app/dist ./dist
EXPOSE 3000
CMD ["serve", "-s", "dist", "-l", "3000"]
```

Build and run:
```bash
docker build -t edutechevent-frontend:latest .
docker run -p 3000:3000 -e VITE_API_URL=https://api.example.com/api edutechevent-frontend:latest
```

### AWS S3 + CloudFront

```bash
# Build
npm run build

# Upload to S3
aws s3 sync dist/ s3://your-bucket-name/

# Invalidate CloudFront cache
aws cloudfront create-invalidation --distribution-id YOUR_DIST_ID --paths "/*"
```

## 📋 Features Guide

### Authentication Flow

1. User registers/logs in
2. Backend returns JWT token
3. Token stored in Zustand auth store
4. Token included in all API requests via Authorization header
5. Protected routes checked by `ProtectedRoute` component

### Event Filtering

- Filter by category
- Filter by date range
- Search by title
- Sort by relevance or date

### Form Validation

All forms use React Hook Form with Zod schema validation:

```typescript
// Example form validation
const schema = z.object({
  email: z.string().email('Invalid email'),
  password: z.string().min(8, 'Password must be at least 8 characters'),
});
```

## 🎨 Styling

### Tailwind CSS Classes

The project uses Tailwind CSS utility classes. Common utilities:

```html
<!-- Spacing -->
<div class="p-4 m-2 mb-8">

<!-- Flexbox -->
<div class="flex justify-center items-center">

<!-- Grid -->
<div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3">

<!-- Colors -->
<button class="bg-blue-500 hover:bg-blue-600 text-white">
```

### Custom Styles

Global styles in `src/index.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

/* Custom component styles */
@layer components {
  .btn-primary {
    @apply px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600;
  }
}
```

## 📦 Dependencies

### Core Dependencies

| Package | Purpose |
|---------|---------|
| `react` | UI library |
| `react-dom` | React DOM rendering |
| `react-router-dom` | Routing |
| `zustand` | State management |
| `@tanstack/react-query` | Data fetching |
| `axios` | HTTP client |
| `tailwindcss` | Styling |
| `react-hook-form` | Form handling |
| `zod` | Schema validation |

### Dev Dependencies

| Package | Purpose |
|---------|---------|
| `vite` | Build tool |
| `typescript` | Type checking |
| `@vitejs/plugin-react` | React plugin for Vite |

## 🐛 Troubleshooting

### Port Already in Use

```bash
# Windows
netstat -ano | findstr :5173
taskkill /PID <PID> /F

# macOS/Linux
lsof -i :5173
kill -9 <PID>
```

### API Connection Issues

1. Check backend is running on correct URL
2. Verify `VITE_API_URL` in `.env.local`
3. Check CORS settings on backend
4. Inspect Network tab in DevTools

### Build Errors

```bash
# Clear cache and reinstall
rm -rf node_modules dist
npm install
npm run build
```

### Hot Reload Not Working

1. Check Vite config
2. Restart dev server: `npm run dev`
3. Clear browser cache

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 🔒 Security

- ✅ HTTPS only in production
- ✅ JWT tokens stored securely
- ✅ XSS protection via React escaping
- ✅ CSRF tokens on state-changing requests
- ✅ Content Security Policy headers
- ✅ Input validation with Zod schemas

## 📊 Performance Optimization

- ✅ Code splitting with React.lazy()
- ✅ Image optimization
- ✅ React Query caching
- ✅ Bundle size monitoring
- ✅ Tree-shaking via ES modules

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📧 Support

For support, email support@edutechevent.com or open an issue on the repository.

---

**Last Updated**: June 2024
**Maintainer**: [Your Name/Team]
