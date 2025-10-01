# Project Prompt: SurfGolfer - Production-Ready Drone Golf Course Management Platform

## Technical Stack

### Frontend:
- **Framework:** React 18+ with TypeScript
- **Build Tool:** Vite (modern, fast)
- **Styling:** Tailwind CSS
- **UI Components:** shadcn/ui (built on Radix UI)
- **Icons:** Lucide React
- **Animations:** Framer Motion
- **Forms:** React Hook Form + Zod validation
- **Routing:** React Router v6
- **State Management:** Zustand or React Context API
- **API Client:** Axios or Fetch API with React Query

## Bootstrapping & Project Setup

```bash
# Initialize with Vite
npm create vite@latest surfergolfer -- --template react-ts

# Essential dependencies
npm install tailwindcss postcss autoprefixer
npm install react-router-dom
npm install framer-motion
npm install lucide-react
npm install axios react-query
npm install @radix-ui/react-dialog @radix-ui/react-dropdown-menu
npm install react-hook-form zod @hookform/resolvers
```

## Docker Configuration

### Multi-stage Dockerfile:

```dockerfile
# Build stage
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### docker-compose.yml:

```yaml
version: '3.8'
services:
  surfergolfer-web:
    build: .
    ports:
      - "80:80"
    environment:
      - NODE_ENV=production
    restart: unless-stopped
```

### nginx.conf (for SPA routing):

```nginx
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

### .dockerignore:

```
node_modules
npm-debug.log
dist
.git
.env
```

## Project Structure

```
surfergolfer/
├── public/
│   └── assets/
├── src/
│   ├── components/
│   │   ├── ui/              # shadcn components
│   │   ├── layout/          # Header, Footer, Layout
│   │   ├── sections/        # Hero, Features, etc.
│   │   └── forms/           # Contact, Demo Request
│   ├── pages/
│   │   ├── Home.tsx
│   │   ├── Solutions.tsx
│   │   ├── Technology.tsx
│   │   ├── Pricing.tsx
│   │   └── Contact.tsx
│   ├── hooks/               # Custom React hooks
│   ├── utils/               # Helper functions
│   ├── types/               # TypeScript types
│   ├── assets/              # Images, videos
│   ├── styles/              # Global CSS
│   ├── App.tsx
│   └── main.tsx
├── Dockerfile
├── docker-compose.yml
├── nginx.conf
├── .dockerignore
├── package.json
├── tsconfig.json
├── vite.config.ts
└── tailwind.config.js
```

## Environment Configuration

### .env.example:

```
VITE_API_URL=https://api.surfergolfer.com
VITE_MAPBOX_TOKEN=your_token_here
VITE_ANALYTICS_ID=your_id_here
```

## Company Overview

SurfGolfer is a technology company that provides drone-based solutions for golf course management. The platform helps course superintendents and managers monitor and maintain tee boxes, fairways, greens, bunkers, and overall course conditions through automated aerial intelligence.

## Design Direction

- **Primary Colors:** Professional blues and greens (tech meets golf)
- **Accent Colors:** Bright highlights for CTAs and data visualization
- **Typography:** Modern sans-serif (Inter, Plus Jakarta Sans)
- **Style:** Clean, data-driven, professional B2B aesthetic
- **Imagery:** Drone photography, aerial course views, before/after comparisons

## Key Pages/Sections

### 1. Hero/Homepage
- Compelling headline about drone technology for golf course management
- Key benefits (time savings, cost reduction, precision maintenance)
- Demo video or interactive aerial view
- Social proof (testimonials, course logos)
- Clear CTA (Book Demo, Get Started)

### 2. Solutions/Features
- **Tee Box Management** - Wear pattern analysis, divot mapping
- **Fairway Monitoring** - Health assessment, irrigation optimization
- **Green Analysis** - Disease detection, speed consistency
- **Bunker Maintenance** - Sand depth mapping, erosion tracking
- **Overall Course Health** - Comprehensive dashboards, trend analysis

### 3. Technology/How It Works
- Drone specifications and capabilities
- AI/ML analysis explanation
- Data collection and reporting process
- Integration with existing course management systems
- Security and privacy measures

### 4. Benefits/ROI
- Cost savings calculator
- Time efficiency metrics
- Case studies with quantifiable results
- Comparison: Traditional vs. SurfGolfer approach

### 5. Pricing
- Tiered plans (Starter, Professional, Enterprise)
- Feature comparison table
- Custom solutions for course networks

### 6. Resources
- Blog (industry insights, maintenance tips, technology updates)
- Case studies
- White papers/research
- FAQ

### 7. About/Company
- Mission and vision
- Team expertise (drone tech + golf course management)
- Partnerships and certifications

### 8. Contact/Demo Request
- Demo booking calendar integration
- Contact form for inquiries
- Regional sales information

## Key Features to Implement

### 1. Homepage Hero Section
- Animated headline with drone footage background
- Clear value proposition
- CTA buttons (Book Demo, Watch Video)
- Animated statistics counter

### 2. Solutions Grid
- Interactive cards for each service area
- Hover effects with course imagery
- Icon-based navigation

### 3. Interactive Course Visualization
- 3D course map with heat overlays
- Toggle between different analysis types
- Before/After comparison slider

### 4. ROI Calculator
- Interactive form with real-time calculations
- Visual chart showing savings over time
- Downloadable PDF report

### 5. Demo Booking System
- Calendar integration
- Form validation
- Confirmation flow

### 6. Testimonials & Case Studies
- Carousel with client logos
- Filterable case study grid
- Video testimonials

### 7. Responsive Navigation
- Mobile-friendly hamburger menu
- Smooth scroll to sections
- Sticky header on scroll

## Interactive Features
- **3D Course Visualization** - Interactive flyover of sample course analysis
- **Live Dashboard Demo** - Simulated real-time course monitoring
- **Before/After Slider** - Show course improvements
- **Heat Maps** - Visual representation of course health data
- **ROI Calculator** - Interactive tool for cost-benefit analysis

## Trust Signals
- Client testimonials and logos
- Industry certifications
- Privacy/security badges
- Awards or recognition
- Press mentions

## Production Deployment Commands

```bash
# Build Docker image
docker build -t surfergolfer:latest .

# Run container locally
docker run -p 8080:80 surfergolfer:latest

# Using docker-compose
docker-compose up -d

# Stop container
docker-compose down

# View logs
docker-compose logs -f
```

## Performance Optimizations
- Code splitting with React.lazy()
- Image optimization (WebP format)
- Lazy loading for below-fold content
- Tree shaking with Vite
- Gzip compression in nginx
- CDN-ready static assets
- Service worker for caching (optional PWA)

## Performance Goals
- Lighthouse score 90+
- First Contentful Paint < 1.5s
- Mobile-first responsive design
- SEO optimized for golf course management keywords

## Security Considerations
- Environment variables for sensitive data
- HTTPS enforcement in production
- CSP headers in nginx
- XSS protection
- CORS configuration

## CI/CD Ready

### .github/workflows/deploy.yml example:

```yaml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Build Docker image
        run: docker build -t surfergolfer .
      - name: Deploy to production
        run: # Your deployment script
```

## Next Steps

1. Initialize the React application with Vite and TypeScript
2. Set up Tailwind CSS and design system
3. Create the layout components (Header, Footer, Navigation)
4. Build out the Hero section with animations
5. Implement the Solutions/Features section
6. Create the interactive ROI calculator
7. Set up Docker configuration
8. Test production build locally
9. Deploy to production environment
10. Set up monitoring and analytics