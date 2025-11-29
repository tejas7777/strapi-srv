# Strapi Blog on Render

A Strapi CMS application configured for deployment on Render with PostgreSQL.

## Quick Start

### Local Development

```bash
# Install dependencies
npm install

# Run in development mode (uses SQLite by default)
npm run develop

# Open http://localhost:1337/admin to create your admin user
```

### Deploy to Render

See [DEPLOYMENT.md](./DEPLOYMENT.md) for complete deployment instructions.

**Quick deploy:**
1. Push this repo to GitHub
2. Go to [Render Dashboard](https://dashboard.render.com)
3. Click "New +" → "Blueprint"
4. Connect your GitHub repo
5. Render will auto-detect `render.yaml` and set everything up!

## What's Configured

- PostgreSQL support (via `pg` package)
- Production-ready database configuration
- Render.com deployment blueprint (`render.yaml`)
- Environment-specific configs (dev uses SQLite, prod uses PostgreSQL)
- Proper security secrets configuration
- Health check endpoint

## Commands

### `develop`

Start your Strapi application with autoReload enabled. [Learn more](https://docs.strapi.io/dev-docs/cli#strapi-develop)

```bash
npm run develop
```

### `start`

Start your Strapi application with autoReload disabled. [Learn more](https://docs.strapi.io/dev-docs/cli#strapi-start)

```bash
npm run start
```

### `build`

Build your admin panel. [Learn more](https://docs.strapi.io/dev-docs/cli#strapi-build)

```bash
npm run build
```

## Deployment

This project is configured for Render deployment. See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed instructions.

## Learn more

- [Resource center](https://strapi.io/resource-center) - Strapi resource center.
- [Strapi documentation](https://docs.strapi.io) - Official Strapi documentation.
- [Strapi tutorials](https://strapi.io/tutorials) - List of tutorials made by the core team and the community.
- [Strapi blog](https://strapi.io/blog) - Official Strapi blog containing articles made by the Strapi team and the community.
- [Changelog](https://strapi.io/changelog) - Find out about the Strapi product updates, new features and general improvements.

Feel free to check out the [Strapi GitHub repository](https://github.com/strapi/strapi). Your feedback and contributions are welcome!

## Community

- [Discord](https://discord.strapi.io) - Come chat with the Strapi community including the core team.
- [Forum](https://forum.strapi.io/) - Place to discuss, ask questions and find answers, show your Strapi project and get feedback or just talk with other Community members.
- [Awesome Strapi](https://github.com/strapi/awesome-strapi) - A curated list of awesome things related to Strapi.

---

<sub>Psst! [Strapi is hiring](https://strapi.io/careers).</sub>
