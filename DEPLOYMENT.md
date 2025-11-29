# Deploying Strapi to Render

This guide will help you deploy your Strapi application to Render.

## Prerequisites

- A Render account (sign up at https://render.com)
- A GitHub account (to connect your repository)
- This Strapi project pushed to a GitHub repository

## Setup Steps

### 1. Push to GitHub

```bash
cd /home/tejas/projects/strapi-srv
git add .
git commit -m "Initial Strapi setup for Render"
git remote add origin <your-github-repo-url>
git push -u origin main
```

### 2. Deploy on Render

You have two options:

#### Option A: Using render.yaml (Recommended)

1. Go to https://dashboard.render.com
2. Click "New +" → "Blueprint"
3. Connect your GitHub repository
4. Render will automatically detect the `render.yaml` file
5. Click "Apply" to create both the web service and PostgreSQL database
6. Wait for the deployment to complete (first build takes ~5-10 minutes)

#### Option B: Manual Setup

1. **Create PostgreSQL Database:**
   - Go to https://dashboard.render.com
   - Click "New +" → "PostgreSQL"
   - Name: `strapi-db`
   - Database: `strapi`
   - User: `strapi`
   - Region: Choose closest to you
   - Plan: Free (or Starter for production)
   - Click "Create Database"

2. **Create Web Service:**
   - Click "New +" → "Web Service"
   - Connect your GitHub repository
   - Configure:
     - Name: `strapi-srv`
     - Region: Same as database
     - Branch: `main`
     - Root Directory: (leave blank)
     - Runtime: Node
     - Build Command: `npm install && npm run build`
     - Start Command: `npm run start`
     - Plan: Free (or Starter for production)

3. **Set Environment Variables:**

   Add these in the "Environment" section:

   ```
   NODE_VERSION=20.11.0
   NODE_ENV=production
   DATABASE_CLIENT=postgres
   DATABASE_URL=<paste-internal-database-url-from-database-page>
   ```

   Generate random secrets for these (use a password generator or run `openssl rand -base64 32`):
   ```
   APP_KEYS=<random-string-1>,<random-string-2>,<random-string-3>,<random-string-4>
   API_TOKEN_SALT=<random-string>
   ADMIN_JWT_SECRET=<random-string>
   TRANSFER_TOKEN_SALT=<random-string>
   ENCRYPTION_KEY=<random-string>
   JWT_SECRET=<random-string>
   ```

4. **Deploy:**
   - Click "Create Web Service"
   - Wait for deployment to complete

### 3. Access Your Strapi Admin

1. Once deployed, visit your Render URL (e.g., `https://strapi-srv.onrender.com`)
2. Add `/admin` to access the admin panel
3. Create your first admin user
4. Start creating content types and building your blog!

## Important Notes

### File Uploads

Render's disk is ephemeral (files are deleted when the service restarts). For production, you should configure an upload provider:

- **Cloudinary** (recommended for images)
- **AWS S3**
- **Google Cloud Storage**

Install a plugin like `@strapi/provider-upload-cloudinary` and configure it in `config/plugins.ts`.

### Database Backups

Make sure to enable automated backups in Render's database settings for production use.

### Custom Domain

To use a custom domain:
1. Go to your web service settings in Render
2. Add your custom domain
3. Update DNS records as instructed
4. Update the `URL` environment variable to match your domain

### Performance Tips

- Use at least the Starter plan ($7/month for web service) for better performance
- Enable caching headers in Strapi
- Use a CDN for static assets
- Consider upgrading database plan for more resources

## Troubleshooting

### Build Fails
- Check that Node version matches (20.x)
- Verify all dependencies are in `package.json`
- Check build logs for specific errors

### Database Connection Issues
- Verify `DATABASE_URL` is set correctly
- Ensure database and web service are in same region
- Check database is running and accessible

### 500 Errors
- Check application logs in Render dashboard
- Verify all environment variables are set
- Ensure secrets are properly generated

## Local Development

To run locally with PostgreSQL:

1. Create a `.env.local` file with your local PostgreSQL credentials
2. Run: `DATABASE_CLIENT=postgres npm run develop`

To run with SQLite (easier for local dev):
```bash
npm run develop
```

## Resources

- [Strapi Documentation](https://docs.strapi.io)
- [Render Documentation](https://render.com/docs)
- [Strapi Deployment Guide](https://docs.strapi.io/dev-docs/deployment)
