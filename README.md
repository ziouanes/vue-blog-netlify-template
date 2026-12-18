# Vue.js Blog Template Powered by Cosmic JS

A simple Vue.js blog that runs on Netlify and uses the [Cosmic JS Headless CMS](https://cosmicjs.com) for content editing. It provides a post feed, single post pages, author pages and a clean, responsive design, ready to deploy on [Netlify](http://netlify.com/).

## Features

- Post feed with cover images, publication dates and authors
- Single post view (`/read/:post`) with title, description and rich-text content
- Author pages (`/by/:author`) listing only that author's posts
- Content loaded from the Cosmic JS REST API (`posts` object type), with a small in-memory cache
- Blog title and labels read from `static/api/blog.json`, with an optional `BLOG_TITLE` override
- Responsive layout driven by device media queries (phone, tablet, laptop, desktop) and smooth scroll animations
- Page loading progress bar (Pace)
- Single-page app routing in history mode, with Netlify redirect rules (`_redirects`) and an Express server for other hosts

## Tech Stack

- Vue 2.5 and Vue Router 3
- Webpack 3, Babel, Sass, PostCSS
- Express (production static server)
- Cosmic JS Headless CMS
- Node.js 8.11.3 (see `.nvmrc`)

## Project Structure

```
├── build/              # Webpack build and dev server scripts
├── config/             # Environment configuration
├── src/
│   ├── components/     # Blog, BlogFeed, BlogPost, BlogNav, BlogTitle, BlogFooter
│   ├── resources/      # API resources: blog, feed, post
│   ├── plugins/        # $resource API plugin and device-queries plugin
│   ├── router/         # Routes: feed, author, post
│   └── sass/           # Styles
├── static/api/         # Blog settings and sample post JSON
├── server.js           # Express server for the built app
├── netlify.toml        # Netlify build settings
└── _redirects          # Netlify SPA redirect rule
```

## Getting Started

### Local development

```bash
cp .env.example .env    # then fill in your Cosmic JS bucket and keys
npm install
npm run dev             # development server with hot reload (port 8080)
```

Other scripts:

```bash
npm run build           # production build into dist/
npm start               # serve dist/ with Express (port 5000 by default)
npm run lint            # lint the source files
```

### Environment variables

| Variable           | Description                                   | Default            |
|--------------------|-----------------------------------------------|--------------------|
| `COSMIC_BUCKET`    | Cosmic JS bucket slug                         | `simple-vue-blog`  |
| `COSMIC_READ_KEY`  | Bucket API read key                           |                    |
| `COSMIC_WRITE_KEY` | Bucket API write key                          |                    |
| `BLOG_TITLE`       | Overrides the blog title                      | `Vue Blog Cosmic JS` |

## Deploying to Netlify

### 1. Deploy to Netlify

Click the button below to deploy the application to Netlify. By default, it is connected to a bucket with demo content.

[![Deploy to Netlify](src/assets/deploy-button.svg "Deploy this application to Netlify")](https://app.netlify.com/start/deploy?repository=https://github.com/cosmicjs/vue-blog-netlify-template)

Netlify runs `npm run build` and publishes the `dist` folder (see `netlify.toml`).

### 2. Create a Cosmic JS bucket

[Install the Simple Vue Blog](https://cosmicjs.com/apps/simple-vue-blog) by clicking `Install Free` on the app page.

![Install App](src/assets/install_app.png)

### 3. Generate credentials

In your bucket dashboard, open `Settings` and then `Basic Settings`. Generate the `API Read Access Key` and `API Write Access Key` and save them. This step is optional but recommended for security.

![Generate Credentials](src/assets/credentials.png)

### 4. Add environment variables on Netlify

In Netlify, open the site settings, go to `Build and Deploy` and scroll down to the `Build environment variables` section. Add the variables listed above (`COSMIC_BUCKET`, `COSMIC_READ_KEY`, `COSMIC_WRITE_KEY`, `BLOG_TITLE`).

![Add Environment Variables](src/assets/env.png)

### 5. Redeploy

Finally, open the Netlify `Deploys` page and trigger a new deploy. The application is now deployed and connected to your Cosmic JS bucket.

![Redeploy](src/assets/redeploy.png)
