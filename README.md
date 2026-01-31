# Christmas Memories - School Event Banner

A responsive web page banner promoting the Independence School District Music Department's virtual Christmas event. Features a festive design with an elegant overlay and dismissible advertisement-style presentation.

## Features

- **Festive Design**: Christmas-themed background with decorative snowflake imagery
- **Responsive Layout**: Adapts to various screen sizes with flexible sizing
- **Gradient Overlay**: Semi-transparent crimson red gradient for text readability
- **Custom Typography**: Uses Adobe Typekit fonts including decorative serif styling
- **Dismissible Banner**: Close button functionality to remove the advertisement
- **Social Media Integration**: Link to the school's Facebook page

## Tech Stack

- **HTML5**: Semantic markup
- **CSS3**:
  - Flexbox layout
  - CSS transforms
  - Custom gradients
  - Web fonts (Adobe Typekit)
- **JavaScript**: Vanilla JS for close button functionality

## Project Structure

```
schooltest/
├── index.html          # Main HTML page
├── style.css           # Stylesheet with all visual styling
└── close.js            # JavaScript for close button functionality
```

## Files Overview

### index.html
The main page structure containing:
- Christmas event announcement
- Event details (grades 4K-5 performances, High School Band & Choir)
- Video availability dates
- Facebook page link

### style.css
Comprehensive styling including:
- Full-page banner with background image
- Crimson gradient overlay (`rgba(220, 20, 60, 0.496)`)
- White text styling for readability
- Close button with CSS-only X icon
- Custom font integration (Sabbath Black serif)
- Responsive text sizing

### close.js
Simple DOM manipulation to remove the banner element when the close button is clicked.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/dootbin/schooltest.git
   cd schooltest
   ```

2. Open `index.html` in your web browser:
   ```bash
   # On Windows
   start index.html

   # On macOS
   open index.html

   # On Linux
   xdg-open index.html
   ```

No build process or server required - this is a static HTML/CSS/JS project.

## Usage

The page displays a full-screen banner advertisement for the school's Christmas event. Users can:
- Read event details
- Click the Facebook link to visit the school's social media page
- Click the X button in the top-right corner to dismiss the banner

## Customization

### Changing the Background Image
Edit `style.css` and modify the `background-image` URL in the `#ad` selector:
```css
#ad {
    background-image: url("your-image-url-here");
}
```

### Changing the Overlay Color
Modify the `background-color` in the `#grad` selector:
```css
#grad {
    background-color: rgba(220, 20, 60, 0.496);  /* Crimson with 50% opacity */
}
```

### Updating Event Information
Edit the content in `index.html` within the `#adText` div.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

Note: Requires JavaScript enabled for close button functionality.

## License

This project is available for educational purposes.
