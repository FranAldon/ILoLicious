# ILoLicious

**Discover the Taste of Iloilo**

ILoLicious is a food discovery web app that helps you explore the distinct flavors of the Seven Districts of Iloilo City, Philippines. From the legendary La Paz Batchoy to Jaro's biscocho and barquillos, Molo's pancit, and local eateries across the city, ILoLicious showcases restaurants, cafes, and pasalubong shops district by district.

## Live Demo

Open `index.html` directly in your browser. No build step, installation, or server is required — it's a vanilla HTML/CSS/JS single-page application.

## Features

- **Seven Districts of Iloilo City** — Browse La Paz, Jaro, Molo, Arevalo (Villa), Mandurriao, City Proper, and Lapuz.
- **District Guides** — Each district includes a signature food, description, and a gallery of featured places with photos, descriptions, website links, and map locations.
- **Category Filtering** — Filter places by All, Meals, Desserts, and Beverages.
- **Search** — Search places, dishes, and districts by keyword (e.g., "batchoy", "seafood", "coffee").
- **User Accounts** — Register, log in, and log out to personalize your experience.
- **Reviews & Ratings** — Leave star ratings and written reviews for places you've visited.
- **Image Lightbox** — Tap any food photo to view it larger with details, place link, and map link.
- **Accessibility** — Skip-to-content link, ARIA labels, keyboard navigation, and responsive design.

## Project Structure

```
ILoLicious/
├── index.html        # Main HTML page (structure + content shells)
├── style.css         # All styles (layout, colors, responsiveness)
├── script.js         # App logic (districts data, navigation, search, reviews, auth UI)
├── images/           # Photo gallery and logo assets
│   ├── LogosPic/
│   └── PhotoGallery/
│       ├── Lapaz/
│       ├── Jaro/
│       ├── Molo/
│       ├── Arevalo/
│       ├── Mandurriao/
│       ├── City Proper/
│       └── Lapuz/
└── README.md         # This file
```

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/FranAldon/ILoLicious.git
   cd ILoLicious
   ```

2. **Open the app**
   ```bash
   # Option 1: Open directly in your browser
   open index.html

   # Option 2: Serve locally (e.g., with Python)
   python3 -m http.server 8000
   # Then visit http://localhost:8000
   ```

No dependencies, npm install, or build tools are needed.

## How It Works

- `index.html` contains the page skeleton: hero header, account box (login/register), district navigation, search bar, category menu, main content area, review lightbox, and footer.
- `style.css` handles all visual styling, responsive breakpoints, the lightbox, category pills, and the district navigation.
- `script.js` holds the `districts` data array (one entry per district with name, description, signature food, and a gallery of places) plus all interactivity: district switching, category filtering, search, account forms, review submission, and lightbox behavior.

## Browser Support

Works on all modern desktop and mobile browsers. Tested on Chrome, Firefox, Safari, and Edge.

## License

This project is open source and available under the [MIT License](LICENSE).

## Credits

ILoLicious &bull; Discover the Taste of Iloilo &copy; 2026

Photos and place details are contributed for showcasing Iloilo City's local food scene.