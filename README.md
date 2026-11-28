Clari is a safe, simulated banking experience that helps people build confidence with everyday online banking.

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `src/app/page.tsx`. The page auto-updates as you edit the file.

## Voice guidance

The “Listen to this page” control uses ElevenLabs text-to-speech. Copy `.env.example` to `.env.local`, then set `ELEVENLABS_API_KEY` and `ELEVENLABS_VOICE_ID` using your account's API key and the voice ID of your chosen British female voice. Keep `.env.local` private; Git ignores it.

You can copy a voice ID from **My Voices** in ElevenLabs. The API key is sent only by the server route, never to the browser. Speech requests disable ElevenLabs request logging.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
