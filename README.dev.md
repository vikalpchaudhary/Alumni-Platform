# Development Setup

## Prerequisites

- Node.js 18+ installed
- npm or yarn package manager
- Supabase account and project
- SendGrid account (for email functionality)

## Local Environment Setup

1. **Clone and install dependencies:**
   ```bash
   npm install
   ```

2. **Set up environment variables:**
   - Copy `.env.example` to `.env.local`
   - Fill in your actual values (see sections below)

3. **Configure Supabase:**
   - Go to your Supabase project dashboard
   - Navigate to Settings > API
   - Copy your Project URL and anon/public key to `.env.local`
   - For admin operations, also copy the service role key

4. **Configure SendGrid:**
   - Go to SendGrid dashboard
   - Create an API key with send permissions
   - Verify a sender email address
   - Add both to `.env.local`

5. **Generate NextAuth secret (if using authentication):**
   ```bash
   openssl rand -base64 32
   ```
   Add the result to `NEXTAUTH_SECRET` in `.env.local`

## Running the Development Server

```bash
npm run dev
```

The application will be available at `http://localhost:3000`

## Available Scripts

- `npm run dev` - Start development server with Turbopack
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint
- `npm run lint:fix` - Fix ESLint issues automatically
- `npm run format` - Format code with Prettier
- `npm run format:check` - Check code formatting
- `npm run seed` - Seed database with sample data

## Environment Variables Reference

### Required for basic functionality:
- `NEXT_PUBLIC_SUPABASE_URL` - Your Supabase project URL
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` - Supabase anonymous/public key

### Required for email functionality:
- `SENDGRID_API_KEY` - SendGrid API key
- `SENDGRID_FROM_EMAIL` - Verified sender email

### Optional but recommended:
- `SUPABASE_SERVICE_ROLE_KEY` - For admin operations
- `NEXTAUTH_SECRET` - For authentication sessions
- `NEXTAUTH_URL` - Base URL for auth callbacks

## Database Setup

If you need to set up database tables, check for migration files or setup scripts in the project.

## Troubleshooting

1. **Port 3000 already in use:** Change the port with `npm run dev -- -p 3001`
2. **Supabase connection issues:** Verify your URL and keys are correct
3. **Email not sending:** Check SendGrid API key and verified sender