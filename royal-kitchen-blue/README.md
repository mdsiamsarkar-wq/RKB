# Royal Kitchen Blue — Website

## Project Structure

```
royal-kitchen-blue/
├── index.html          ← Main website page
├── css/
│   └── style.css       ← All styles
├── js/
│   └── main.js         ← All JavaScript
├── images/             ← All food/restaurant photos
│   └── *.jpg
└── README.md
```

## How to Run

### Option 1 — Open directly in browser
Just double-click `index.html` to open it in your browser.

### Option 2 — Local dev server (recommended)
Using VS Code with Live Server extension:
1. Open the `royal-kitchen-blue` folder in VS Code
2. Right-click `index.html` → "Open with Live Server"

### Option 3 — Node.js simple server
```bash
cd royal-kitchen-blue
npx serve .
```

## Deploying

### Free Hosting Options
- **Netlify**: Drag and drop the folder at netlify.com/drop
- **Vercel**: Run `npx vercel` in the folder
- **GitHub Pages**: Push to GitHub, enable Pages in settings

## Customisation

### Update Phone Number
In `index.html`, search for `01745-853244` and `01575-315131` to update.

### Update Email
Search for `yeasinhimel222@gmail.com`.

### Update Facebook Link
Search for `https://www.facebook.com/RKBsherpur.Bd`.

### Update Address / Map
In the Contact section, replace the Google Maps iframe `src` with your actual embed URL:
1. Go to maps.google.com
2. Search your location
3. Click Share → Embed a map → Copy HTML
4. Replace the `src="..."` in the iframe tag

### Add More Menu Items
Copy any `.menu-card` block in `index.html` and update:
- The image `src`
- The `data-cat` attribute (biryani / grills / fastfood / sides)
- The title and description text

### Change Colors
Edit the CSS variables at the top of `css/style.css`:
```css
:root {
  --gold: #C9A84C;       /* Main gold accent */
  --black: #0A0A0A;      /* Background */
  --accent: #8B1A1A;     /* Red accent */
}
```

## Features
- ✅ Responsive (mobile, tablet, desktop)
- ✅ Hero image slideshow
- ✅ Menu category filter tabs
- ✅ Gallery with lightbox
- ✅ Smooth scroll animations
- ✅ Fixed navbar with scroll effect
- ✅ Floating "Order Now" button (Facebook Messenger)
- ✅ Google Maps embed
- ✅ Mobile hamburger menu
- ✅ Preloader animation

## Contact Info (as per owner)
- Phone: 01745-853244 / 01575-315131
- Email: yeasinhimel222@gmail.com
- Facebook: facebook.com/RKBsherpur.Bd
- Address: MC76+X22, Dublagari, Cholkpota, Sherpur 5840
