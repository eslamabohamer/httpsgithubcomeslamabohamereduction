# Education Platform

A modern education web application built with React 19, TypeScript, and Vite, styled with Tailwind CSS and shadcn/ui components, with Supabase as the backend service.

## Tech Stack

- React 19 + TypeScript
- Vite
- Tailwind CSS + shadcn/ui (Radix UI)
- React Router
- Supabase
- React Hook Form + Zod
- Recharts

## Getting Started

### Prerequisites

- Node.js 18 or later
- npm

### Installation

```bash
git clone https://github.com/eslamabohamer/httpsgithubcomeslamabohamereduction.git
cd httpsgithubcomeslamabohamereduction
npm install
```

### Environment Variables

Create a `.env` file in the project root with your own Supabase keys:

```bash
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Never commit real secrets to the repository. The `.env` file is excluded via `.gitignore`.

### Development

```bash
npm run dev
```

### Build

```bash
npm run build
npm run preview
```

## Project Structure

```text
src/
  components/   Reusable UI components
  contexts/     React context providers
  lib/          Shared utilities
  pages/        Route pages
  services/     API and data services
  types/        TypeScript types
```

## Author

Built by [Eslam](https://github.com/eslamabohamer).
