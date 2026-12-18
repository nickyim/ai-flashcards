# AI Flashcards

A flashcard generator built with Next.js. Enter a topic or paste some content and an OpenAI model turns it into a set of study flashcards you can save and review.

## Features

- Generate flashcards from any topic or text using OpenAI (`gpt-4o-mini`)
- Sign in and sign up with Clerk authentication
- Save flashcard sets to Firebase
- Stripe checkout for a paid plan
- Material UI interface

## Tech Stack

- Next.js 14 (React 18), Material UI
- OpenAI API
- Clerk (auth), Firebase (storage), Stripe (payments)

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a `.env.local` file with your own keys:
   ```
   OPENAI_API_KEY=
   STRIPE_SECRET_KEY=
   NEXT_PUBLIC_STRIPE_PUBLIC_KEY=
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
   CLERK_SECRET_KEY=
   NEXT_PUBLIC_FIREBASE_API_KEY=
   NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
   NEXT_PUBLIC_FIREBASE_PROJECT_ID=
   NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
   NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
   NEXT_PUBLIC_FIREBASE_APP_ID=
   ```
3. Start the dev server:
   ```bash
   npm run dev
   ```
   Then open http://localhost:3000.
