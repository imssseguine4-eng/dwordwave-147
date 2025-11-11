# MarketPulse Insight - Static Supermarket Offers Blog

This project is a static, fully responsive, and SEO-optimized blog built using only HTML and CSS. It is designed to be lightweight, fast, and easily deployable on various free static hosting platforms like Netlify, Vercel, GitHub Pages, and others.

The blog, **MarketPulse Insight**, focuses on providing information about the latest supermarket offers and deals, with a focus on helping users save money on their grocery shopping.

## Project Details

*   **Blog Name:** MarketPulse Insight
*   **Language:** English (North America)
*   **Theme:** CleanSpace (A minimal, modern, and content-focused design)
*   **Font:** Inter (A clean and highly readable sans-serif font)
*   **Tone of Voice:** Informative & Straightforward

## Features

*   **Fully Static:** Built with only HTML and CSS. No JavaScript, frameworks, or backend dependencies.
*   **Responsive Design:** Mobile-first design that adapts seamlessly to all screen sizes, from mobile phones to desktops, using CSS Flexbox and Grid.
*   **SEO Optimized:** Utilizes semantic HTML tags (`<article>`, `<nav>`, `<aside>`), proper heading structure, and unique `meta` tags (title, description, keywords) for each page.
*   **Cross-Browser Compatible:** Tested to work on modern web browsers.
*   **Easy to Deploy:** Simply upload the project files to any static web host. No build process is required.
*   **Structured Content:** Clear separation of content into main pages and detailed article pages for different supermarket chains.

## File Structure

The project is organized into a flat structure for simplicity and ease of deployment.

```
/
|-- index.html               # Homepage
|-- offers.html              # Offers overview page
|-- about.html               # About Us page
|-- contact.html             # Contact page
|-- styles.css               # Single CSS file for all styling
|-- README.md                # This file
|
|-- checkers-*.html          # 5 articles for Checkers
|-- shoprite-*.html          # 5 articles for Shoprite
|-- pick-n-pay-*.html        # 5 articles for Pick n Pay
|-- woolworths-*.html        # 5 articles for Woolworths
|-- spar-*.html              # 5 articles for Spar
|-- makro-*.html             # 5 articles for Makro
|-- boxer-*.html             # 5 articles for Boxer
|-- food-lovers-*.html       # 5 articles for Food Lovers Market
|-- bluff-meat-supply-*.html # 5 articles for Bluff Meat Supply
```

## How to Deploy

Deploying this static site is straightforward on any platform that supports static file hosting. Here are the general steps for popular services:

### GitHub Pages / GitLab Pages

1.  Create a new repository on GitHub or GitLab.
2.  Push all the project files (`.html`, `.css`) to the repository.
3.  Go to the repository settings and enable Pages.
4.  Set the source branch to `main` (or `master`) and the folder to `/` (root).
5.  Your site will be live at the provided URL.

### Netlify / Vercel / Cloudflare Pages

1.  Create an account on the platform of your choice.
2.  Connect your Git repository (e.g., GitHub, GitLab).
3.  Select the repository containing the project files.
4.  The platform will automatically detect it's a static site. There are no build settings to configure.
5.  Click "Deploy". Your site will be built and deployed instantly.

### Surge.sh

1.  Install the Surge CLI: `npm install --global surge`
2.  Navigate to the project directory in your terminal.
3.  Run the command: `surge`
4.  Follow the prompts to log in or create an account and confirm the deployment path. Your site will be live in seconds.
