# Aarambh AI (Minimal)

A super simple Next.js AI chatbot that uses the OpenAI API. **No database needed.**
Perfect for fast deployment on **Vercel**.

## Quick Start
1. Copy `.env.example` to `.env.local` and add your key.
2. Install & run:
   ```bash
   npm install
   npm run dev
   ```

## Deploy to Vercel
1. Push this project to GitHub.
2. Import on Vercel.
3. Add env var `OPENAI_API_KEY`.
4. Deploy.

## Optional
- `NEXT_PUBLIC_APP_NAME` (title)
- `OPENAI_MODEL` (default: `gpt-4o-mini`)
- `OPENAI_BASE_URL` for compatible providers.
