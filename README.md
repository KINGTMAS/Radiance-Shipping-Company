# Radiance Shippin Company

A responsive, single-page business website for **Radiance Company**, built with HTML and CSS. The site presents the brand, showcases products, explains the company, and makes it easy for customers to place orders through WhatsApp.

## Features

- Fixed navigation with links to Home, Product, About, and Contact Us sections.
- Full-screen hero section with a brand introduction and call-to-action buttons.
- Product showcase, including a Men's Fashion Set.
- WhatsApp order links with pre-filled messages.
- About section describing the company's product range and service.
- Contact section with social media links for TikTok, Facebook, and Instagram.
- Floating WhatsApp contact button.
- Dark-themed design with blue and orange accent colours.
- Mobile layout adjustments for smaller screens.

## Technologies Used

- **HTML5** — page structure and content.
- **CSS3** — layout, colours, typography, effects, animations, and responsive styling.

> This project does not currently require JavaScript or an external framework.

## Project Structure

```text
radiance-company/
├── index.html
├── style.css
└── README.md
```

Keep `index.html` and `style.css` in the same folder. The HTML file loads the stylesheet using:

```html
<link rel="stylesheet" href="style.css">
```

## Getting Started

No installation or build process is required.

1. Download or clone the project.
2. Make sure `index.html` and `style.css` are in the same folder.
3. Open `index.html` in a web browser.

### Run with Visual Studio Code

1. Open Visual Studio Code.
2. Select **File → Open Folder** and choose the project folder.
3. Open `index.html`.
4. Preview it in a browser. If you have the Live Server extension installed, right-click `index.html` and select **Open with Live Server**.

## Contact and Orders

The website uses WhatsApp for customer enquiries and product orders.

- **WhatsApp:** [+234 906 391 1828](https://wa.me/2349063911828)

The order buttons open WhatsApp with a pre-filled message. Customers can review and send the message from WhatsApp.

## Customisation

- **Change page text:** Edit the relevant headings and paragraphs in `index.html`.
- **Change colours and layout:** Edit the CSS rules in `style.css`.
- **Change product details:** Update the product names, descriptions, images, and WhatsApp order messages in `index.html`.
- **Change the WhatsApp number:** Update the `wa.me` links in `index.html`. Use the international country code and digits only in the URL.
- **Change social media destinations:** Update the TikTok, Facebook, and Instagram links in the contact section.

## Notes

- Product images are embedded directly in the HTML as Base64 data, so separate image files are not required for those embedded images.
- The navigation links scroll to sections on the same page.
- On screens 640px wide or smaller, the navigation links are hidden and the hero buttons are arranged vertically.
- Check all contact and social media links before publishing the website.

## License

No license is specified for this project. Add a license file if you intend to distribute or reuse the code publicly.
