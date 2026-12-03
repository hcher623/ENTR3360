# CareerCompass (ENTR 3360)

CareerCompass is a career-exploration web app that helps people connect their interests, skills, values, and work preferences with potential career paths. Explore career profiles, review personalized recommendations, and save careers and reflection notes to revisit later.

**Live app:** [entr-3360-kappa.vercel.app](https://entr-3360-kappa.vercel.app)

## Features

- Explore career profiles with information about roles, skills, interests, work environments, education, and career outlook.
- Discover career recommendations based on personal preferences and profile data.
- Review example personas and career pathways.
- Create an account and sign in; authenticated users can keep private saved careers and notes.
- Browse the app's discovery, recommendations, results, dashboard, and saved-records areas.

## Tech stack

- [Next.js](https://nextjs.org/) 16 with React 19
- JavaScript and CSS
- [Supabase](https://supabase.com/) for authentication and data
- NextAuth for Google sign-in support
- [Vercel](https://vercel.com/) for deployment

## Run locally

### Prerequisites

- Node.js (use a current LTS release)
- npm
- A Supabase project for features that require Supabase

### Install and start

```bash
git clone https://github.com/hcher623/ENTR3360.git
cd ENTR3360
npm install
cp .env.example .env.local
```

Edit `.env.local` and provide the credentials for the services you intend to use. At minimum, configure the Supabase project URL and public anon key. For Google sign-in, configure the Google OAuth credentials and an application secret as required by the auth configuration. Do not commit `.env.local` or any real credentials.

Start the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the local Next.js development server on port 3000. |
| `npm run build` | Create a production build. |
| `npm run start` | Serve the production build on port 3000. Run `npm run build` first. |

## Supabase and deployment

1. Create a Supabase project and set `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` in your local environment and Vercel project settings.
2. If using Google sign-in, configure the Google OAuth credentials and required auth secret in the appropriate environment settings. Add your local and production URLs to the relevant provider redirect/allowed URL settings.
3. Apply the database schema and seed data from [`supabase_seed.sql`](./supabase_seed.sql) if your setup requires the included sample schema/data.
4. Deploy the repository through Vercel and add the required environment variables for the Production, Preview, and Development environments.

See [`VERCEL_AND_SUPABASE_SETUP.md`](./VERCEL_AND_SUPABASE_SETUP.md) for the repository's deployment and Supabase configuration notes. Keep secrets private and use your own service credentials.

## Project structure

```text
app/                       Next.js routes and UI
  career/                  Career detail pages
  components/              Shared interface components
  context/                 Application context
  dashboard/                Dashboard
  discover/                 Career discovery
  recommendations/          Recommendations
  results/                  Results
  saved/                    Saved careers and records
auth.js                    NextAuth configuration
lib/                       Shared application utilities
public/                    Static assets
supabase_seed.sql          Supabase schema and sample data
VERCEL_AND_SUPABASE_SETUP.md  Deployment setup notes
```

## License

No license has been specified for this repository. Contact the repository owner before reusing or distributing the code.
