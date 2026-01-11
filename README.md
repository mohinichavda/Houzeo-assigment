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


