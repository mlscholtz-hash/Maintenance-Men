Maintenance Men — Next.js starter

Quick start:
1. unzip the project
2. npm install
3. create .env with the variables described below
4. npm run dev

Environment variables (example .env.local):
NEXTAUTH_SECRET=your_random_secret
DATABASE_URL=postgresql://user:pass@host:5432/dbname
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...

Notes:
- This scaffold includes mock APIs for chat/image upload/booking and placeholders for Stripe and NextAuth.
- Replace mock implementations with production-ready code when you're ready to deploy.
