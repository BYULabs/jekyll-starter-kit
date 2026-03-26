# Jekyll Boilerplate with Tailwind CSS

A modern Jekyll boilerplate featuring Tailwind CSS, PostCSS, and essential Jekyll plugins to kickstart your static site projects.

## Features

- **Jekyll 4.4.1** - Fast, simple static site generator
- **Tailwind CSS 3.4.1** - Utility-first CSS framework for rapid UI development
- **PostCSS & Autoprefixer** - Modern CSS processing and browser compatibility
- **Jekyll Plugins:**
  - `jekyll-feed` - Generates RSS Feed
  - `jekyll-seo-tag` - Adds SEO meta tags
  - `jekyll-sitemap` - Automatically generates sitemap.xml
- **Minima Theme** - Clean, responsive default theme
- **Live Reload** - Auto-refresh during development

## Requirements

- **Ruby 3.0.0+** (check with `ruby --version`)
- **Node.js 14+** (check with `node --version`)
- **Bundler** (install with `gem install bundler`)

## Quick Start

### 1. Install Dependencies

```bash
# Install Ruby gems
bundle install

# Install Node.js packages
npm install
```

### 2. Development Mode

Start both Tailwind CSS watch and Jekyll development server in parallel:

```bash
npm start
```

Or run them separately:

```bash
# Terminal 1: Watch Tailwind CSS
npm run dev

# Terminal 2: Start Jekyll server
npm run jekyll:dev
```

The site will be available at `http://localhost:4000`

## Available Commands

### NPM Scripts

| Command | Description |
|---------|-------------|
| `npm start` | Start both Tailwind watch and Jekyll dev server (recommended) |
| `npm run dev` | Watch Tailwind CSS and regenerate output on changes |
| `npm run build` | Build minified Tailwind CSS for production |
| `npm run jekyll:dev` | Start Jekyll development server with live reload |
| `npm run jekyll:build` | Build static site for production |

## Project Structure

```
├── _config.yml              # Jekyll configuration
├── _includes/               # Reusable HTML snippets
│   ├── footer.html
│   ├── head.html
│   ├── header.html
│   └── google-analytics.html
├── _layouts/                # Page templates
│   ├── default.html
│   ├── page.html
│   └── post.html
├── _posts/                  # Blog posts
│   └── 2026-03-26-welcome-to-jekyll.markdown
├── _sass/                   # Sass/SCSS files
├── assets/
│   ├── css/
│   │   ├── input.css        # Tailwind entry point
│   │   └── output.css       # Generated CSS (do not edit)
│   ├── images/
│   └── js/
├── node_modules/            # Node.js dependencies
├── vendor/                  # Ruby gems
├── _site/                   # Generated static site (build output)
├── Gemfile                  # Ruby dependencies
├── package.json             # Node.js dependencies & scripts
├── tailwind.config.js       # Tailwind CSS configuration
└── postcss.config.js        # PostCSS & Autoprefixer configuration
```

## Configuration

### Site Settings

Edit `_config.yml` to customize your site:

```yaml
title: Your awesome title
email: your-email@example.com
description: >-
  Write an awesome description for your new site here.
baseurl: ""                              # for subpath deployment
url: "http://example.com"               # your site URL
twitter_username: your_handle
github_username: your_handle
```

### Tailwind CSS

Customize Tailwind in `tailwind.config.js`:

```javascript
module.exports = {
  content: [
    './_includes/**/*.{js,_js,ts,jsx,tsx}',
    './_layouts/**/*.{js,_js,ts,jsx,tsx}',
    './_posts/**/*.{js,_js,ts,jsx,tsx}',
    './**/*.{html,md}'
  ],
  // Add your theme customizations here
}
```

## Creating Content

### Create a New Blog Post

Create a file in `_posts/` with the naming convention: `YYYY-MM-DD-title.markdown`

```markdown
---
layout: post
title: "My First Post"
date: 2026-03-26 10:30:00 +0000
categories: jekyll
---

Your post content goes here...
```

### Create a New Page

Create a `.markdown` file in the root directory:

```markdown
---
layout: page
title: About
permalink: /about/
---

Your page content goes here...
```

## Building for Production

```bash
# Build Tailwind CSS (minified)
npm run build

# Build Jekyll site
npm run jekyll:build
```

The static site will be generated in the `_site/` directory, ready for deployment.

## Deployment

### GitHub Pages

1. Push to GitHub repository
2. Enable GitHub Pages in repository settings
3. Select main branch as source

### Static Host (Netlify, Vercel, etc.)

1. Connect your repository
2. Build command: `npm run build && npm run jekyll:build`
3. Publish directory: `_site`

## Troubleshooting

### Port 4000 already in use

```bash
bundle exec jekyll serve --port 4001
```

### Tailwind CSS not compiling

Ensure you're running `npm run dev` or using `npm start`. Check that `assets/css/input.css` exists.

### Changes not reflecting

- **Jekyll**: Restart the server with `Ctrl+C` and run again
- **Tailwind**: Ensure file paths in `tailwind.config.js` match your template files

### Bundle errors

Reinstall dependencies:

```bash
bundle install
rm -rf vendor/
bundle install
```

## Further Reading

- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Markdown Syntax](https://www.markdownguide.org/)

## License

MIT

## Support

For issues or questions, refer to the documentation links above or check Jekyll's GitHub issues.
