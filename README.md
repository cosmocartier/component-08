# Infinite Horizontal Slider - Next.js Component

A sophisticated infinite horizontal image slider built with Next.js 15 and React 19. This component features smooth animations, parallax effects, and responsive design for both desktop and mobile devices.

## 🎯 Features

### Core Functionality
- **Infinite Horizontal Scrolling**: Seamlessly loops through content without visible endpoints
- **Multiple Interaction Methods**: 
  - Mouse wheel scrolling
  - Touch gestures (swipe) for mobile devices
  - Click and drag functionality
- **Smooth Animations**: 60fps animations using `requestAnimationFrame`
- **Parallax Effects**: Images move at different speeds creating depth
- **Responsive Design**: Adapts to different screen sizes

### Interactive Elements
- **Hover Effects**: Project titles and navigation arrows appear on hover
- **Click Navigation**: Navigate to project pages (with drag detection to prevent accidental clicks)
- **Visual Feedback**: Smooth transitions and state-based animations

### Technical Features
- **Performance Optimized**: LERP interpolation, velocity-based movement, efficient slide recycling
- **Mobile Responsive**: Different slide sizes and interaction patterns for mobile
- **Accessibility**: Proper event handling and user interaction states
- **Modern Stack**: Built with Next.js 15 and React 19

## 🏗️ Project Structure

```
├── src/
│   ├── app/
│   │   ├── layout.js          # Root layout component
│   │   ├── page.js            # Main page with navigation and slider
│   │   ├── globals.css        # Global styles and slider CSS
│   │   └── sample-project/    # Sample project page
│   └── components/
│       └── Slider/
│           ├── Slider.jsx     # Main slider component (314 lines)
│           └── sliderData.js  # Project data configuration
├── public/
│   ├── slider_img_01.jpg      # Project images (8 total)
│   ├── slider_img_02.jpg
│   └── ... (slider_img_08.jpg)
├── package.json               # Dependencies and scripts
├── next.config.mjs           # Next.js configuration
└── jsconfig.json             # JavaScript configuration
```

## 🚀 Quick Start

### Prerequisites
- **Node.js**: Version 18.17 or higher
- **npm**: Version 9 or higher (or yarn/pnpm/bun)

### Local Development

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd cg-infinite-horizontal-slider-nextjs
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   # or
   bun install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   # or
   bun dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000) to see the application.

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## 📦 Dependencies

### Core Dependencies
```json
{
  "react": "19.1.0",
  "react-dom": "19.1.0", 
  "next": "15.4.1"
}
```

### Development Dependencies
- **ESLint**: Code linting
- **Next.js ESLint Config**: Next.js specific linting rules

## 🎨 Customization

### Adding New Projects

1. **Add images to `/public/` directory**
   ```bash
   # Add your images with naming convention
   slider_img_09.jpg
   slider_img_10.jpg
   # etc.
   ```

2. **Update project data in `src/components/Slider/sliderData.js`**
   ```javascript
   export const sliderData = [
     {
       title: "Your Project Title",
       img: "/slider_img_09.jpg",
       url: "/your-project-page",
     },
     // ... more projects
   ];
   ```

3. **Create project pages** (optional)
   - Add new pages in `src/app/your-project-page/page.jsx`
   - Follow the sample project structure

### Styling Customization

The main styles are in `src/app/globals.css`. Key customization points:

- **Colors**: Modify CSS variables for theme colors
- **Typography**: Change font family in the `@import` statement
- **Slide Dimensions**: Adjust `.slide` width and height
- **Animation Speed**: Modify `SCROLL_SPEED` and `LERP_FACTOR` in `Slider.jsx`

### Slider Configuration

Key configuration options in `src/components/Slider/Slider.jsx`:

```javascript
const config = {
  SCROLL_SPEED: 1.75,    // Mouse wheel sensitivity
  LERP_FACTOR: 0.05,     // Animation smoothness (0-1)
  MAX_VELOCITY: 150,     // Maximum scroll speed
};
```

## 🚀 Deployment

### Vercel (Recommended)

1. **Connect your repository to Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Import your Git repository
   - Vercel will automatically detect Next.js and configure deployment

2. **Environment Variables** (if needed)
   - Add any environment variables in Vercel dashboard
   - This project doesn't require any by default

3. **Deploy**
   - Push to your main branch
   - Vercel will automatically deploy

### Other Platforms

#### Netlify
1. **Build command**: `npm run build`
2. **Publish directory**: `.next`
3. **Node version**: 18.17 or higher

#### Railway
1. **Deploy from GitHub**
2. **Build command**: `npm run build`
3. **Start command**: `npm start`

#### DigitalOcean App Platform
1. **Source**: Connect GitHub repository
2. **Build command**: `npm run build`
3. **Run command**: `npm start`

#### AWS Amplify
1. **Connect repository**
2. **Build settings**:
   - Build command: `npm run build`
   - Output directory: `.next`

### Manual Server Deployment

1. **Build the application**
   ```bash
   npm run build
   ```

2. **Start production server**
   ```bash
   npm start
   ```

3. **Environment setup**
   ```bash
   # Set Node.js environment
   export NODE_ENV=production
   
   # Set port (optional, defaults to 3000)
   export PORT=3000
   ```

4. **Process management** (recommended)
   ```bash
   # Using PM2
   npm install -g pm2
   pm2 start npm --name "slider-app" -- start
   pm2 save
   pm2 startup
   ```

## 🔧 Configuration Files

### `next.config.mjs`
```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Add custom Next.js configuration here
};

export default nextConfig;
```

### `jsconfig.json`
```json
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

## 📱 Browser Support

- **Modern Browsers**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **Mobile**: iOS Safari 14+, Chrome Mobile 90+
- **Features Used**: 
  - CSS Grid and Flexbox
  - ES6+ JavaScript features
  - Touch events
  - CSS transforms and animations

## 🐛 Troubleshooting

### Common Issues

1. **Images not loading**
   - Ensure images are in the `/public/` directory
   - Check file paths in `sliderData.js`
   - Verify image file names match exactly

2. **Slider not working on mobile**
   - Check touch event handling
   - Verify viewport meta tag is present
   - Test on actual mobile device (not just dev tools)

3. **Performance issues**
   - Reduce image sizes
   - Check for memory leaks in animation loop
   - Optimize image formats (WebP recommended)

4. **Build errors**
   - Clear `.next` directory: `rm -rf .next`
   - Reinstall dependencies: `rm -rf node_modules && npm install`
   - Check Node.js version compatibility

### Performance Optimization

- **Image Optimization**: Use WebP format and appropriate sizes
- **Lazy Loading**: Consider implementing for large image sets
- **Caching**: Configure proper cache headers for static assets
- **CDN**: Use CDN for image delivery in production

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Built with [Next.js](https://nextjs.org/)
- Icons and design inspiration from various sources
- Performance optimizations based on modern web standards

---

**Note**: This is a demonstration component. For production use, consider adding error boundaries, loading states, and comprehensive testing.
