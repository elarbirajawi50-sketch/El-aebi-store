# 🍽️ Chez Zio — Premium Moroccan Fine Dining

A luxury restaurant website featuring interactive 3D graphics, responsive design, and seamless user experience.

**Live Site:** [View Website](https://elarbirajawi50-sketch.github.io/El-aebi-store/)

---

## 📋 Features

### ✨ Interactive Elements
- **3D Hero Canvas** - Animated tagine with mouse parallax and steam particles
- **Draggable 3D Crest** - Interactive rotating Moroccan star emblem
- **Smooth Scroll Reveals** - Content animates in as you scroll
- **Responsive Navigation** - Glassmorphic navbar with smooth transitions

### 🎯 Sections
- **Hero** - Striking landing with call-to-action buttons
- **Statistics Bar** - Key metrics and operational hours
- **About Us** - Restaurant story with value pillars
- **Menu** - Three tabbed categories (Mains, Starters, Drinks)
- **Reviews** - Customer testimonials with ratings
- **Hours & Location** - Embedded Google Maps and contact info
- **Footer** - Quick links and copyright

### 📱 Responsive Design
- Desktop (1200px+)
- Tablet (768px - 1024px)
- Mobile (< 768px)
- Touch-friendly interactions

---

## 🚀 Quick Start

### Option 1: Open Locally
```bash
# Simply open in your browser
open index.html
```

### Option 2: Local Server (Recommended)
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js
npx http-server

# Using PHP
php -S localhost:8000
```

Then visit: `http://localhost:8000`

### Option 3: Deploy to GitHub Pages
```bash
# Already configured! Just push to main branch
git push origin main
```

Visit: `https://elarbirajawi50-sketch.github.io/El-aebi-store/`

---

## 🛠️ Customization Guide

### Update Restaurant Details
Edit the following in `index.html`:

```html
<!-- Navigation Logo -->
<a class="nav-logo" href="#">Chez <em>Zio</em></a>

<!-- Contact Numbers -->
<a href="tel:+212521211122">+212 521 211 122</a>

<!-- Address -->
<div class="loc-val">Lotissement Mojamaa El Kheir 980,<br>Settat 26000, Morocco</div>

<!-- Hours -->
<span class="h-time">12:00 PM – 2:00 AM</span>
```

### Change Colors
Edit CSS variables in `<style>` section:

```css
:root {
  --bg:        #0F0505;      /* Dark background */
  --burgundy:  #6B1A1A;      /* Primary brand color */
  --gold:      #D4A325;      /* Accent color */
  --cream:     #F7EAD3;      /* Text color */
}
```

### Update Images
Replace image URLs in:
- Hero section: `hero-photo-side img`
- About section: `.about-photos img`
- Menu items: Photo URLs in `menuData` object
- Google Maps: `map-frame iframe src`

### Customize Menu Items
Edit the `menuData` object in the script section:

```javascript
const menuData = {
  mains: [
    {
      img: 'image-url',
      name: 'Dish Name',
      desc: 'Description',
      price: '75 MAD',
      tag: 'Label'
    },
    // Add more items...
  ],
  starters: [ /* ... */ ],
  drinks: [ /* ... */ ]
};
```

---

## 📦 Technical Stack

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with flexbox/grid
- **JavaScript (Vanilla)** - No dependencies
- **Three.js** - 3D graphics library (CDN)
- **Google Fonts** - Typography
- **Unsplash API** - Stock photography

---

## 🎨 Browser Support

| Browser | Support |
|---------|---------|
| Chrome  | ✅ Full |
| Firefox | ✅ Full |
| Safari  | ✅ Full |
| Edge    | ✅ Full |
| Mobile  | ✅ Full |

**Minimum Requirements:** ES6 support, WebGL

---

## 📱 Mobile Optimization

The website is fully responsive with:
- Touch-friendly interactive elements
- Optimized image loading
- Mobile-first design approach
- Hamburger menu (navigation hidden on mobile)

---

## ⚡ Performance Tips

✅ **Already Implemented:**
- Lazy loading for images
- Optimized image formats (WebP fallbacks)
- Minimal CSS/JS bundling
- Hardware-accelerated animations

**Further Optimization:**
- Implement image CDN (Cloudflare, Imgix)
- Add service worker for offline support
- Minify CSS/JS for production
- Enable GZIP compression on server

---

## 📞 Contact & Support

**Restaurant Contact:**
- Phone: +212 521 211 122
- Address: Lotissement Mojamaa El Kheir 980, Settat 26000, Morocco
- Hours: 12:00 PM – 2:00 AM (Daily)

---

## 📄 License

© 2026 Chez Zio · Settat, Morocco · Premium Dining

All rights reserved.

---

## 🔧 Troubleshooting

### 3D Canvas Not Showing?
- Check browser console for WebGL errors
- Ensure graphics card drivers are updated
- Try a different browser (Chrome/Firefox recommended)

### Images Not Loading?
- Check internet connection
- Verify image URLs are accessible
- Use a CDN for faster loading

### Smooth Scroll Not Working?
- Enable smooth scroll in browser settings
- Fallback: `scroll-behavior: auto;` in CSS

---

**Made with ❤️ for Chez Zio**
