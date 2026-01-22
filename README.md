# Layali & Thread - Website

A beautifully crafted website for Layali & Thread, a modest fashion brand for Muslimahs in the West.

## Overview

This website features a dark feminine aesthetic with deep burgundy, purple, and gold tones, creating an elegant and whimsical atmosphere while maintaining values aligned with Islamic principles.

## Features

- **Responsive Design**: Fully responsive across all devices (desktop, tablet, mobile)
- **Multiple Pages**:
  - Homepage with hero section and featured collections
  - Shop page with filterable products
  - About page with brand story and values
  - Contact page with form and social links
- **Smooth Animations**: Scroll-triggered animations and smooth transitions
- **Mobile Navigation**: Hamburger menu for mobile devices
- **Interactive Elements**: Form submissions, cart functionality placeholders
- **Dark Feminine Aesthetic**: Sophisticated color palette and elegant typography

## Getting Started

### Viewing the Website

1. Navigate to the `layali-thread-website` folder
2. Open `index.html` in your web browser
3. Navigate between pages using the menu

### Customization

#### Adding Your Own Images

The website currently uses gradient placeholders. To add your product images:

1. Place your images in the `images/` folder
2. Update the image placeholders in the HTML files:
   - For homepage: Edit `index.html` and replace `.image-placeholder` divs
   - For shop page: Edit `shop.html` and replace `.product-image` styles

Example:
```html
<!-- Before -->
<div class="image-placeholder" style="background: linear-gradient(...)"></div>

<!-- After -->
<img src="images/your-product.jpg" alt="Product Name">
```

#### Customizing Colors

All colors are defined in CSS variables in `css/style.css`:

```css
:root {
    --primary-dark: #1a0b1a;
    --secondary-dark: #2d1b2e;
    --accent-burgundy: #6b2a5c;
    --accent-purple: #4a1942;
    --accent-gold: #d4af37;
    /* ... more colors */
}
```

Change these values to customize the entire color scheme.

#### Updating Content

- **Homepage**: Edit `index.html`
- **Shop Products**: Edit `shop.html` - add more product cards by copying the `.product-card` structure
- **About Story**: Edit `about.html` - customize your brand story
- **Contact Info**: Edit `contact.html` - update email, phone, and address

#### Adding More Products

To add products to the shop page, copy this structure in `shop.html`:

```html
<div class="product-card">
    <div class="product-image">
        <!-- Your product image here -->
    </div>
    <div class="product-info">
        <div class="product-category">Category Name</div>
        <h3 class="product-name">Product Name</h3>
        <p class="product-description">Product description...</p>
        <div class="product-footer">
            <span class="product-price">£XX.XX</span>
            <button class="add-to-cart">Add to Cart</button>
        </div>
    </div>
</div>
```

## File Structure

```
layali-thread-website/
├── index.html          # Homepage
├── shop.html          # Shop/Collections page
├── about.html         # About/Story page
├── contact.html       # Contact page
├── css/
│   └── style.css      # Main stylesheet
├── js/
│   └── main.js        # JavaScript interactions
├── images/            # Place your images here
└── README.md          # This file
```

## Features to Implement

This is a front-end prototype. To make it fully functional, you'll need to:

1. **E-commerce Backend**:
   - Integrate with Shopify, WooCommerce, or custom backend
   - Add real shopping cart functionality
   - Set up payment processing (Stripe, PayPal, etc.)

2. **Form Handling**:
   - Connect contact form to email service (EmailJS, Formspree, or backend)
   - Set up newsletter subscription (Mailchimp, ConvertKit, etc.)

3. **Search Functionality**:
   - Implement product search feature
   - Add filtering and sorting logic

4. **Content Management**:
   - Consider using a CMS (Contentful, Sanity, or WordPress)
   - Makes updating content easier without coding

5. **Analytics**:
   - Add Google Analytics or similar for tracking
   - Set up conversion tracking

## Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Design Philosophy

The website embodies:

- **Modesty**: Respectful presentation aligned with Islamic values
- **Elegance**: Sophisticated dark feminine aesthetic
- **Whimsy**: Flowing animations and delicate details
- **Professionalism**: Clean, modern layout and typography
- **Cultural Respect**: Design choices that honor Muslim identity

## Typography

- **Headings**: Cormorant Garamond (elegant serif)
- **Body Text**: Montserrat (clean sans-serif)

## Color Palette

- **Primary Dark**: #1a0b1a (Deep purple-black)
- **Accent Burgundy**: #6b2a5c (Rich burgundy)
- **Accent Gold**: #d4af37 (Warm gold for highlights)
- **Text Light**: #f5f0f6 (Soft white)

## Support

For customization help or questions:
- Review the code comments in each file
- Customize CSS variables for quick style changes
- Use browser developer tools to inspect and modify

## Next Steps

1. Add your product photography
2. Customize text content to match your brand voice
3. Update contact information
4. Add social media links
5. Consider hosting options (Netlify, Vercel, GitHub Pages for static sites)
6. Implement backend functionality for e-commerce

---

Built with care for Layali & Thread
*Where elegance meets modesty*
