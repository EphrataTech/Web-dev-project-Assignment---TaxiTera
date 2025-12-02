# TaxiTera HTML/CSS Version

This is a pure HTML and CSS version of the TaxiTera website, converted from the Next.js implementation. This version contains no JavaScript frameworks and uses only vanilla HTML, CSS, and minimal JavaScript for interactivity.

## Structure

```
html-version/
├── css/
│   └── styles.css          # All styles in one file
├── js/
│   └── main.js            # Minimal JavaScript for interactivity
├── images/                # Image assets (reference client/public)
├── index.html             # Homepage
├── about.html             # About page
├── services.html          # Services page
├── login.html             # Login page
├── register.html          # Registration page
└── README.md              # This file
```

## Features

- **Pure HTML/CSS**: No frameworks or build tools required
- **Responsive Design**: Mobile-first approach with media queries
- **Modern UI**: Gradient effects, glassmorphism, and smooth animations
- **Interactive Elements**: Mobile menu, FAQ accordion, form handling
- **All Pages Included**: Home, About, Services, Login, Register

## Usage

1. Open any HTML file in a web browser
2. All styles are in `css/styles.css`
3. JavaScript functionality is in `js/main.js`
4. Images reference the `client/public` folder (adjust paths as needed)

## Pages

- **index.html**: Homepage with hero, about, services, pricing, FAQ sections
- **about.html**: About page with company information
- **services.html**: Services page with vehicle options
- **login.html**: Login form page
- **register.html**: Registration form page

## Styling

The CSS uses:
- CSS Variables for theming
- Flexbox and Grid for layouts
- CSS animations and transitions
- Responsive breakpoints at 768px and 640px

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge).

## Notes

- Image paths reference `../client/public/` - adjust if needed
- Forms have basic JavaScript handlers - connect to your backend API
- Mobile menu and FAQ accordion use vanilla JavaScript
- All styling matches the original Next.js design

