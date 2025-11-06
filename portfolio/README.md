# Modern Portfolio Website

A stunning, modern portfolio website built with Next.js 16, Tailwind CSS, and Framer Motion. Features a clean, ShadCN-inspired design with smooth animations and a fully responsive layout.

## Features

- **Modern Tech Stack**: Built with Next.js 16, TypeScript, and Tailwind CSS
- **Smooth Animations**: Powered by Framer Motion for buttery-smooth interactions
- **Clean Design**: ShadCN-inspired component library with beautiful UI elements
- **Fully Responsive**: Looks great on all devices from mobile to desktop
- **Dark Mode Support**: Automatic dark mode based on system preferences
- **SEO Optimized**: Proper meta tags and semantic HTML
- **Fast Performance**: Optimized for speed with static site generation

## Sections

- **Hero**: Eye-catching introduction with animated text and CTAs
- **About**: Personal introduction with feature highlights
- **Projects**: Showcase your best work with project cards
- **Skills**: Display your technical skills organized by category
- **Contact**: Multiple ways for people to get in touch

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

### Installation

1. Navigate to the portfolio directory:
```bash
cd portfolio
```

2. Install dependencies:
```bash
npm install
```

3. Run the development server:
```bash
npm run dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Customization

### Personal Information

Edit the following in `app/page.tsx`:

- **Your Name**: Line 78 - Replace "Your Name"
- **Tagline**: Line 87 - Update the description
- **Social Links**: Lines 108-134 - Update GitHub, LinkedIn, and email URLs
- **About Section**: Lines 157-165 - Write your personal bio
- **Projects**: Lines 224-242 - Add your real projects
- **Skills**: Lines 286-308 - List your actual skills
- **Contact**: Lines 333-340 - Update contact information

### Metadata

Update SEO metadata in `app/layout.tsx`:

- **Title**: Line 16
- **Description**: Line 17
- **Keywords**: Line 18

### Colors & Theme

Customize colors in `app/globals.css`:

- Light mode colors: Lines 4-15
- Dark mode colors: Lines 21-33

## Project Structure

```
portfolio/
├── app/
│   ├── layout.tsx       # Root layout with metadata
│   ├── page.tsx         # Main portfolio page
│   └── globals.css      # Global styles and theme
├── components/
│   ├── Button.tsx       # Animated button component
│   ├── Card.tsx         # Card components with variants
│   └── Badge.tsx        # Badge/tag component
└── public/              # Static assets
```

## Building for Production

Build the production version:

```bash
npm run build
```

Start the production server:

```bash
npm start
```

## Deployment

This portfolio can be deployed to:

- **Vercel** (Recommended): One-click deployment
- **Netlify**: Automatic deployments from Git
- **GitHub Pages**: Static export support
- **Any Node.js hosting**: Self-hosted option

### Vercel Deployment

1. Push your code to GitHub
2. Visit [vercel.com](https://vercel.com)
3. Import your repository
4. Deploy with default settings

## Technologies Used

- [Next.js 16](https://nextjs.org/) - React framework
- [TypeScript](https://www.typescriptlang.org/) - Type safety
- [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS
- [Framer Motion](https://www.framer.com/motion/) - Animation library
- [Lucide React](https://lucide.dev/) - Icon library

## License

MIT License - feel free to use this template for your own portfolio!

## Support

For issues or questions, please open an issue on GitHub.
