# Final Girl Mail Club

A subscription-based mail club website with art sales powered by Stripe.

## Features

- 📬 Mail club subscription management
- 🎨 Art sales marketplace
- 💳 Stripe payment integration
- 👤 User accounts and authentication
- 📧 Order notifications

## Tech Stack

- **Frontend**: Next.js (React)
- **Payments**: Stripe
- **Database**: PostgreSQL (recommended)
- **Hosting**: Vercel (or similar)

## Getting Started

### Prerequisites
- Node.js 16+ 
- npm or yarn
- Stripe account

### Installation

1. Clone the repository:
```bash
git clone https://github.com/finalgirlmailclub-hash/finalgirlmailclub.git
cd finalgirlmailclub
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.example .env.local
```

4. Add your Stripe keys to `.env.local`

5. Run the development server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
finalgirlmailclub/
├── app/                      # Next.js app directory
│   ├── page.js              # Home page
│   ├── layout.js            # Root layout
│   ├── api/                 # API routes
│   │   ├── stripe/          # Stripe webhook handlers
│   │   ├── products/        # Product endpoints
│   │   └── subscriptions/   # Subscription endpoints
│   ├── products/            # Product pages
│   ├── subscription/        # Subscription pages
│   └── cart/                # Shopping cart pages
├── components/              # Reusable React components
│   ├── Header.js
│   ├── Footer.js
│   ├── ProductCard.js
│   └── StripeCheckout.js
├── lib/                     # Utility functions
│   ├── stripe.js            # Stripe helper functions
│   └── database.js          # Database queries
├── styles/                  # CSS/styling
├── public/                  # Static assets (images, logos)
├── .env.example             # Environment variables template
├── next.config.js
└── package.json
```

## Documentation

- [Stripe Integration Guide](./docs/stripe-setup.md)
- [Database Setup](./docs/database-setup.md)
- [Deployment Guide](./docs/deployment.md)

## License

MIT
