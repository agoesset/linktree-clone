# Linktree Clone

A modern, responsive Linktree-style landing page built with Vite, Tailwind CSS, and Typed.js. This project serves as a personal link hub for Agus Setiawan, showcasing various professional profiles and contact methods.

## Features

- **Responsive Design**: Optimized for mobile, tablet, and desktop viewing
- **Animated Typing Effect**: Dynamic role display using Typed.js
- **Modern UI**: Dark theme with gradient backgrounds and smooth hover effects
- **Social Links**: Quick access to email, phone, website, and calendar
- **Action Buttons**: Direct links to portfolio, consultation booking, YouTube, and products
- **Fast Performance**: Built with Vite for lightning-fast development and builds

## Tech Stack

- **Frontend Framework**: Vite
- **Styling**: Tailwind CSS v4
- **Animations**: Typed.js
- **Icons**: Font Awesome
- **Fonts**: Plus Jakarta Sans & Onest
- **Deployment**: Cloudflare Pages

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/your-username/linktree-clone.git
cd linktree-clone
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open [http://localhost:5173](http://localhost:5173) in your browser.

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Deployment

This project is configured for deployment on Cloudflare Pages:

1. Build the project: `npm run build`
2. The `dist` folder contains the production-ready files
3. Deploy the `dist` folder to Cloudflare Pages

## Customization

To customize this for your own use:

1. Update the profile information in `index.html`:
   - Change the name, profile picture, and bio
   - Modify the social links and action buttons
   - Update the footer copyright year

2. Customize the styling in `src/style.css`:
   - Adjust color variables in the `@theme` block
   - Modify fonts and other design elements

3. Update the typing animation strings in `src/main.js`

## Project Structure

```
linktree-clone/
├── public/
│   ├── blue-tick.svg
│   └── vite.svg
├── src/
│   ├── main.js
│   └── style.css
├── index.html
├── package.json
├── vite.config.js
├── wrangler.jsonc
└── README.md
```

## License

All rights reserved © 2025 Agus Setiawan

## Contributing

This is a personal project, but feel free to fork and customize for your own use!