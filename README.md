# Houzeo Real Estate Search - Vue.js Application

A responsive real estate search page built with Vue.js that displays property listings with an interactive map, filters, and smooth animations.

## 🚀 Features

- **Responsive Design**: Optimized for desktop and mobile (iPhone 14 Pro Max)
- **Interactive Map**: Visual representation of property locations with clickable markers
- **Advanced Filtering**: Search by location, status, price, property type, and more
- **Image Slider**: Multiple property images with smooth transitions
- **Smooth Animations**: Hover effects, transitions, and pulse animations
- **Lazy Loading**: Optimized image loading for better performance
- **Property Cards**: Detailed information including price, beds, baths, and square footage

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Node.js (v14.0 or higher)
- npm (v6.0 or higher) or yarn (v1.22 or higher)
- Git

## 🛠️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/houzeo-assignment.git
cd houzeo-assignment
```

### 2. Install Dependencies

```bash
npm install
# or
yarn install
```

### 3. Run Development Server

```bash
npm run serve
# or
yarn serve
```

The application will be available at `http://localhost:8080`

### 4. Build for Production

```bash
npm run build
# or
yarn build
```

## 📁 Project Structure

```
houzeo-assignment/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Header.vue
│   │   ├── FilterBar.vue
│   │   ├── MapSection.vue
│   │   ├── PropertyCard.vue
│   │   └── PropertyListings.vue
│   ├── App.vue
│   └── main.js
├── package.json
└── README.md
```

## 🎨 Component Overview

### Header.vue
- Responsive header with logo centered
- Navigation menu (desktop)
- Contact information and sign-in option

### FilterBar.vue
- Location search with clear button
- Property status dropdown (For Sale/Sold)
- Price range filter
- Beds & Baths filter
- Property type selector
- Additional filters button
- Saved searches button
- Start Free Listing CTA button
- **Hover Effects**: Smooth border color transitions on all inputs

### MapSection.vue
- Interactive property map with markers
- Zoom in/out controls
- Property information popups on hover
- Click to select properties
- Responsive layout (hides on mobile, shows above listings)

### PropertyCard.vue
- **Image Slider**: 
  - Multiple images per property
  - Navigation arrows (visible on hover)
  - Bullet indicators (visible on hover)
  - Image counter badge
  - Lazy loading for performance
- **Property Details**:
  - Type badge (e.g., "House For Sale")
  - Price display
  - Beds, baths, and square footage
  - Full address with location icon
  - Days on market
- **Interactive Elements**:
  - Favorite/heart icon with pulse animation on hover
  - Box shadow effect on card hover
  - View details button
  - Smooth transform on hover

### PropertyListings.vue
- Property count display
- Sort functionality (New Listing, Price, Beds, Square Footage)
- Scrollable property grid
- Empty state message

## 🎯 Assignment Requirements Checklist

### ✅ Completed Features

1. **Header**
   - [x] Logo centered
   - [x] Responsive design

2. **Filter Bar**
   - [x] Location search
   - [x] Status dropdown
   - [x] Price filter
   - [x] Beds & Baths filter
   - [x] Property type filter
   - [x] Save button
   - [x] Hover transition effects on inputs

3. **Map Section**
   - [x] Interactive map display
   - [x] Property markers
   - [x] Zoom controls (Bonus)
   - [x] Click to select properties (Bonus)

4. **Property Listings**
   - [x] Image slider with multiple images
   - [x] Navigation arrows (show on hover)
   - [x] Bullet indicators (show on hover)
   - [x] Property type label
   - [x] Price display
   - [x] Beds, baths, sqft
   - [x] Full address
   - [x] Days on market
   - [x] Favorite heart icon with pulse animation
   - [x] Box shadow on card hover
   - [x] Lazy loading for images

5. **Sorting**
   - [x] Sort by dropdown (New Listing, Price, etc.)

6. **Responsive Design**
   - [x] Desktop layout (map left, listings right)
   - [x] Mobile layout (iPhone 14 Pro Max - 430 x 932px)
   - [x] Map behavior on mobile

7. **Performance**
   - [x] Lazy loading for images
   - [x] Optimized rendering
   - [x] Smooth animations

8. **Code Quality**
   - [x] Clean, modular Vue components
   - [x] Well-commented code
   - [x] Best practices followed
   - [x] Cross-browser compatible

## 📱 Responsive Breakpoints

- **Desktop**: 1024px and above
- **Tablet**: 768px - 1023px
- **Mobile**: Below 768px
- **iPhone 14 Pro Max**: 430 x 932px (specifically targeted)

## 🎭 Animations & Effects

1. **Filter Bar Inputs**: Border color transition on hover (300ms)
2. **Heart Icon**: Pulse animation on hover
3. **Property Card**: 
   - Box shadow increase on hover
   - Slight upward translation (-4px)
   - Image scale effect (1.05x)
4. **Image Slider**: Smooth fade transitions
5. **Buttons**: Scale and shadow effects

## 🚀 Git Commands & Deployment

### Initialize Git Repository

```bash
# Initialize git if not already done
git init

# Add all files
git add .

# Commit changes
git commit -m "Initial commit: Houzeo real estate search page"
```

### Create GitHub Repository

1. Go to [GitHub.com](https://github.com)
2. Click "New Repository"
3. Name it: `houzeo-assignment`
4. Don't initialize with README (we already have one)
5. Click "Create Repository"

### Push to GitHub

```bash
# Add remote repository
git remote add origin https://github.com/yourusername/houzeo-assignment.git

# Push to main branch
git branch -M main
git push -u origin main
```

### Update Existing Repository

```bash
# Check status
git status

# Add modified files
git add .

# Commit with message
git commit -m "Update: [describe your changes]"

# Push changes
git push origin main
```

### Common Git Commands

```bash
# Check current status
git status

# View commit history
git log --oneline

# Create new branch
git checkout -b feature/new-feature

# Switch branches
git checkout main

# Merge branch
git merge feature/new-feature

# Pull latest changes
git pull origin main

# Discard local changes
git checkout -- filename

# View differences
git diff
```

### Creating a Release/Tag

```bash
# Create a tag for submission
git tag -a v1.0.0 -m "Assignment submission version"

# Push tag to GitHub
git push origin v1.0.0
```

## 📦 Creating Submission ZIP

### Method 1: Using Git

```bash
# Create zip excluding node_modules and git files
git archive -o houzeo-assignment.zip HEAD
```

### Method 2: Manual

1. Copy project folder
2. Delete `node_modules` folder
3. Delete `.git` folder
4. Zip the remaining files

### What to Include in ZIP

```
✅ Include:
- src/ folder
- public/ folder
- package.json
- README.md
- any config files (.eslintrc, vue.config.js, etc.)

❌ Exclude:
- node_modules/
- .git/
- dist/
- .DS_Store
- Any IDE-specific files
```

## 🧪 Testing

### Manual Testing Checklist

- [ ] Test on Chrome, Firefox, Safari
- [ ] Test responsive design on different screen sizes
- [ ] Test image slider functionality
- [ ] Test filter interactions
- [ ] Test favorite/heart icon
- [ ] Test map interactions
- [ ] Test sorting functionality
- [ ] Verify lazy loading works
- [ ] Check all hover effects
- [ ] Test on mobile device (iPhone 14 Pro Max if possible)

## 🐛 Troubleshooting

### Port Already in Use

```bash
# Kill process on port 8080
lsof -ti:8080 | xargs kill -9

# Or use different port
npm run serve -- --port 3000
```

### Module Not Found

```bash
# Clear node modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Images Not Loading

- Check image URLs are correct
- Verify internet connection (images are from Unsplash)
- Check browser console for errors

## 📞 Support

For questions or issues:
- Create an issue in the GitHub repository
- Contact: [your-email@example.com]

## 📄 License

This project is created for assignment purposes.

## 👨‍💻 Author

Your Name - [Your GitHub Profile](https://github.com/yourusername)

---

## 📸 Screenshots

### Desktop View
(Include screenshot of desktop layout)

### Mobile View
(Include screenshot of mobile layout - iPhone 14 Pro Max)

### Features Demo
(Include GIFs showing hover effects, image slider, etc.)

---

**Submission Date**: January 11, 2026
**Assignment**: HTML Developer Position - Houzeo
**Technologies**: Vue.js 3, Tailwind CSS, JavaScript ES6+