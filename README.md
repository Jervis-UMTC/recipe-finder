# Recipe Finder 🍽️

A simple, responsive web application that allows users to search for delicious recipes from around the world using TheMealDB API.

![Recipe Finder](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## Features

- 🔍 **Recipe Search**: Search for recipes by meal name or keywords
- 📱 **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- 📋 **Detailed Recipe View**: View complete recipe details including:
  - High-quality meal images
  - Step-by-step cooking instructions
  - Complete ingredients list with measurements
  - Recipe categories
  - YouTube video links (when available)
- ⚡ **Fast Loading**: Optimized performance with smooth transitions
- 🎨 **Modern UI**: Clean, intuitive interface with hover effects and animations
- ♿ **Accessibility**: Keyboard navigation support and focus indicators

## Demo

The application provides an intuitive interface where users can:
1. Search for recipes using the search bar
2. Browse through recipe cards with images and categories
3. Click on any recipe to view detailed instructions and ingredients
4. Watch cooking videos via integrated YouTube links
5. Navigate back to search results with scroll position memory

## Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: Modern styling with CSS Grid, Flexbox, and custom properties
- **Vanilla JavaScript**: ES6+ features with async/await for API calls
- **Font Awesome**: Icons for enhanced visual appeal
- **TheMealDB API**: Recipe data source

## Getting Started

### Prerequisites

- A modern web browser
- Internet connection (for API calls and CDN resources)

### Installation

1. Clone or download the repository
2. Ensure you have the following files in your project directory:
   ```
   recipe-finder/
   ├── index.html
   ├── styles.css
   ├── script.js
   └── README.md
   ```

3. Open `index.html` in your web browser

That's it! No build process or dependencies required.

## File Structure

```
recipe-finder/
├── index.html          # Main HTML structure
├── styles.css          # CSS styles and responsive design
├── script.js           # JavaScript functionality and API integration
└── README.md           # Project documentation
```

## API Integration

This application uses [TheMealDB API](https://www.themealdb.com/api.php) to fetch recipe data:

- **Search Endpoint**: `https://www.themealdb.com/api/json/v1/1/search.php?s={searchTerm}`
- **Lookup Endpoint**: `https://www.themealdb.com/api/json/v1/1/lookup.php?i={mealId}`

The API is free to use and doesn't require authentication.

## Browser Compatibility

- ✅ Chrome (recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Edge
- ✅ Mobile browsers

## Features in Detail

### Search Functionality
- Real-time search with loading indicators
- Error handling for failed requests
- Empty search validation
- Enter key support for quick searching

### Recipe Cards
- Responsive grid layout
- Hover animations
- Category badges
- High-quality meal thumbnails

### Recipe Details
- Full-screen recipe view
- Organized ingredients list with checkmarks
- Step-by-step instructions
- YouTube integration
- Smooth scroll and navigation

### User Experience
- Loading states and feedback
- Error messages for failed searches
- Scroll position memory
- Smooth transitions and animations

## Customization

### Colors and Theming
The application uses CSS custom properties for easy theming:

```css
:root {
  --primary: #ff7e5f;           /* Main brand color */
  --primary-dark: #eb5e41;      /* Darker variant */
  --primary-light: #ffb199;     /* Lighter variant */
  --secondary: #0ba360;         /* Accent color */
  /* ... other variables */
}
```

### Responsive Breakpoints
- Desktop: > 600px
- Mobile: ≤ 600px

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## Known Issues

- The free TheMealDB API has limited recipe data
- Some recipes may not have YouTube videos available
- Search is limited to meal names and may not work with all ingredient searches

## Future Enhancements

- [ ] Advanced filtering (by category, cuisine, dietary restrictions)
- [ ] Favorite recipes functionality
- [ ] Recipe sharing capabilities
- [ ] Print-friendly recipe format
- [ ] Offline support with service workers
- [ ] Recipe rating and reviews
- [ ] Shopping list generator

## License

This project is open source and available under the [MIT License](LICENSE).

## Acknowledgments

- [TheMealDB](https://www.themealdb.com/) for providing the free recipe API
- [Font Awesome](https://fontawesome.com/) for the icon library
- [Google Fonts](https://fonts.google.com/) for typography

## Contact

If you have any questions, suggestions, or feedback, please feel free to open an issue or reach out!

---

**Enjoy cooking! 👨‍🍳👩‍🍳**
