# SoftwareDev Agency - Web App

Next.js + React frontend for client projects.

## Getting Started

```bash
npm install
npm run dev
```

Open http://localhost:3000

## Build for Production

```bash
npm run build
npm start
```

## Testing

```bash
npm test
npm run test:watch
```

## Deployment

Automatically deployed on git push to main via GitHub Actions → Vercel.

## Project Structure

```
├── app/           # Next.js app router pages
├── components/    # Reusable React components
├── lib/           # Utilities and helpers
├── public/        # Static assets
├── styles/        # Global styles
└── tests/         # Jest tests
```

## Contributing

- Create feature branch: `git checkout -b feature/name`
- Test locally: `npm test`
- Push and create PR
- CI/CD will run tests and deploy on approval

## Stack

- **Framework:** Next.js 15
- **UI Library:** React 18
- **Styling:** Tailwind CSS
- **Testing:** Jest + React Testing Library
- **HTTP:** Axios

## CI/CD Test

Pipeline test commit on Tue Mar  3 09:12:01 PM EST 2026
