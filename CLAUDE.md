# CLAUDE.md - Next.js Geist Template

## Repository Overview

This is a **Next.js 15.3.2** template project using the modern App Router architecture with Geist typography, Tailwind CSS, and Turbopack bundling. The project follows Next.js best practices and is optimized for performance and developer experience.

**Important Note:** This repository currently only contains build artifacts in the `.next` directory. The source code should follow the structure outlined below.

## Tech Stack

| Technology | Version/Type | Purpose |
|-----------|-------------|---------|
| **Next.js** | 15.3.2 | React framework with Server Components |
| **React** | 19+ | UI library with RSC support |
| **TypeScript** | Latest | Type-safe development |
| **Tailwind CSS** | Latest | Utility-first CSS framework |
| **Turbopack** | Default in Next.js 15 | Fast bundler (replaces Webpack) |
| **Geist Font** | Variable fonts | Primary typography system |
| **Radix UI** | Latest | Accessible component primitives |
| **PostCSS** | Latest | CSS processing pipeline |

## Project Structure

```
nextjs-geist-template/
├── src/
│   └── app/                      # App Router directory
│       ├── layout.tsx            # Root layout with font configuration
│       ├── page.tsx              # Home page (/) route
│       ├── globals.css           # Global styles with Tailwind directives
│       └── favicon.ico           # Site favicon
├── public/                       # Static assets (fonts, images)
├── .next/                        # Build output (DO NOT EDIT)
├── node_modules/                 # Dependencies
├── next.config.js                # Next.js configuration
├── tsconfig.json                 # TypeScript configuration
├── tailwind.config.js            # Tailwind configuration
├── postcss.config.mjs            # PostCSS configuration
├── package.json                  # Project dependencies
└── .gitignore                    # Git ignore patterns
```

## Architecture & Key Concepts

### App Router (Next.js 15)

This project uses the **App Router** (not Pages Router), which provides:

- **Server Components by default** - Components are server-rendered unless marked with `'use client'`
- **File-system based routing** - Folders in `src/app/` define routes
- **Layout hierarchy** - Shared layouts via `layout.tsx` files
- **React Server Components (RSC)** - Improved performance and reduced bundle size

### Routing Patterns

```
src/app/
├── layout.tsx              → Root layout for all pages
├── page.tsx                → / route (home page)
├── about/
│   └── page.tsx            → /about route
├── blog/
│   ├── layout.tsx          → Shared layout for blog pages
│   ├── page.tsx            → /blog route
│   └── [slug]/
│       └── page.tsx        → /blog/[slug] dynamic route
└── api/
    └── hello/
        └── route.ts        → /api/hello API endpoint
```

### Server vs Client Components

**Server Components (default):**
```tsx
// src/app/page.tsx
export default function HomePage() {
  // Runs on server, no JavaScript sent to client
  return <div>Server component</div>
}
```

**Client Components (interactive):**
```tsx
'use client' // Required directive at top of file

import { useState } from 'react'

export default function Counter() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(count + 1)}>{count}</button>
}
```

**Best Practice:** Use Server Components by default, add `'use client'` only when you need:
- Browser APIs (window, localStorage)
- Event handlers (onClick, onChange)
- React hooks (useState, useEffect)
- Third-party libraries that use client-only features

## Styling System

### Tailwind CSS Configuration

The project uses **Tailwind CSS** with custom configuration:

**globals.css structure:**
```css
@layer properties { /* CSS resets and custom properties */ }
@layer components { /* Reusable component styles */ }
@layer utilities { /* Custom utility classes */ }
```

**CSS Variables available:**
```css
--font-geist-sans: "Geist", "Geist Fallback"
--font-geist-mono: "Geist Mono", "Geist Mono Fallback"
--spacing: 8px /* Or custom value */
--rounded-sm, --rounded-md, --rounded-lg, --rounded-full
--shadow-sm, --shadow-md, --shadow-lg, --shadow-2xl
```

### Typography: Geist Fonts

The project uses **Geist** (sans-serif) and **Geist Mono** (monospace) variable fonts from Vercel.

**Font Features:**
- Variable font weights (100-900)
- Optimized loading with `font-display: swap`
- Unicode-range subsetting for efficient loading
- Fallback fonts with metric overrides to prevent layout shift (CLS)
- Latin, Latin Extended, and Cyrillic support

**Usage in layout.tsx:**
```tsx
import { GeistSans } from 'next/font/google'
import { GeistMono } from 'next/font/google'

const geistSans = GeistSans({
  subsets: ['latin'],
  variable: '--font-geist-sans',
})

const geistMono = GeistMono({
  subsets: ['latin'],
  variable: '--font-geist-mono',
})

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={`${geistSans.variable} ${geistMono.variable}`}>
      <body>{children}</body>
    </html>
  )
}
```

**Applying fonts:**
```tsx
<div className="font-sans">Uses Geist sans-serif</div>
<code className="font-mono">Uses Geist monospace</code>
```

## Development Workflows

### Setup & Installation

```bash
# Install dependencies
npm install

# Start development server (with Turbopack)
npm run dev

# Development server runs on http://localhost:3000
```

### Common Commands

```bash
npm run dev          # Start dev server with Turbopack HMR
npm run build        # Production build
npm run start        # Start production server
npm run lint         # Run ESLint
npm run type-check   # TypeScript type checking
```

### Development Server Features

**Turbopack advantages:**
- ~10x faster than Webpack in many cases
- Incremental computation
- Fast Hot Module Replacement (HMR)
- Optimized for large codebases

**Development URLs:**
- `http://localhost:3000/` - HTML page
- `http://localhost:3000/?_rsc=...` - React Server Component payload (internal)
- `http://localhost:3000/favicon.ico` - Dynamically served favicon

### File Watching

Turbopack automatically watches for changes:
- `.tsx`, `.ts`, `.jsx`, `.js` files
- `.css` files with PostCSS processing
- `next.config.js` (requires server restart)
- `tailwind.config.js` (hot reloaded)

## Code Conventions

### TypeScript

**Always use TypeScript for new files:**
```tsx
// ✅ Good - Typed props
interface PageProps {
  params: { slug: string }
  searchParams: { [key: string]: string | string[] | undefined }
}

export default function Page({ params, searchParams }: PageProps) {
  return <div>{params.slug}</div>
}

// ❌ Avoid - Untyped props
export default function Page({ params, searchParams }) {
  return <div>{params.slug}</div>
}
```

### Component Structure

**Recommended component pattern:**
```tsx
// ComponentName.tsx or page.tsx

// 1. Imports
import { type ComponentProps } from 'react'
import { ChildComponent } from './ChildComponent'

// 2. Types/Interfaces
interface ComponentNameProps {
  title: string
  children?: React.ReactNode
}

// 3. Component
export default function ComponentName({ title, children }: ComponentNameProps) {
  // Logic here

  return (
    <div>
      <h1>{title}</h1>
      {children}
    </div>
  )
}

// 4. Sub-components (if small and related)
function SubComponent() {
  return <span>Sub</span>
}
```

### Naming Conventions

| Type | Convention | Example |
|------|-----------|---------|
| Components | PascalCase | `UserProfile.tsx` |
| Pages | `page.tsx` | `app/blog/page.tsx` |
| Layouts | `layout.tsx` | `app/blog/layout.tsx` |
| API Routes | `route.ts` | `app/api/users/route.ts` |
| Utilities | camelCase | `formatDate.ts` |
| Constants | UPPER_CASE | `MAX_RETRIES` |
| CSS Modules | camelCase | `button.module.css` |

### Import Organization

```tsx
// 1. External dependencies
import { useState } from 'react'
import Link from 'next/link'

// 2. Internal components
import { Button } from '@/components/Button'
import { Header } from '@/components/Header'

// 3. Utilities & helpers
import { formatDate } from '@/lib/utils'

// 4. Types
import type { User } from '@/types'

// 5. Styles
import styles from './styles.module.css'
import './global.css'
```

### File Organization

**Recommended structure for larger apps:**
```
src/
├── app/                    # App Router pages
│   ├── (auth)/            # Route group (doesn't affect URL)
│   │   ├── login/
│   │   └── register/
│   ├── api/               # API routes
│   └── dashboard/
├── components/            # Reusable components
│   ├── ui/               # Base UI components
│   │   ├── Button.tsx
│   │   └── Input.tsx
│   └── features/         # Feature-specific components
│       └── UserProfile.tsx
├── lib/                  # Utility functions
│   ├── utils.ts
│   └── api.ts
├── hooks/               # Custom React hooks
│   └── useUser.ts
├── types/               # TypeScript types
│   └── index.ts
└── styles/              # Global styles
    └── globals.css
```

## Performance Optimization

### Code Splitting

Next.js automatically code-splits by route. For additional splitting:

```tsx
// Dynamic imports for client components
import dynamic from 'next/dynamic'

const HeavyComponent = dynamic(() => import('./HeavyComponent'), {
  loading: () => <div>Loading...</div>,
  ssr: false, // Disable server-side rendering if needed
})
```

### Image Optimization

```tsx
import Image from 'next/image'

// ✅ Optimized images
<Image
  src="/hero.jpg"
  alt="Hero"
  width={1200}
  height={600}
  priority // For above-the-fold images
/>

// ❌ Avoid standard img tags
<img src="/hero.jpg" alt="Hero" />
```

### Font Optimization

Already configured with Geist fonts using `next/font`:
- Automatic font subsetting
- Zero layout shift with fallback metrics
- Preloading critical font files

### Bundle Size

- **Server Components** - Keep heavy logic server-side
- **Tree shaking** - Import only what you need from libraries
- **Radix UI pattern** - Import specific components: `import { Dialog } from '@radix-ui/react-dialog'`

## Working with Radix UI

This project includes Radix UI primitives for accessible components.

**Example usage:**
```tsx
'use client'

import * as Dialog from '@radix-ui/react-dialog'

export function Modal() {
  return (
    <Dialog.Root>
      <Dialog.Trigger>Open</Dialog.Trigger>
      <Dialog.Portal>
        <Dialog.Overlay />
        <Dialog.Content>
          <Dialog.Title>Title</Dialog.Title>
          <Dialog.Description>Description</Dialog.Description>
          <Dialog.Close>Close</Dialog.Close>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  )
}
```

**Key Radix components available:**
- Dialog (modals)
- DropdownMenu
- Popover
- Tooltip
- Select
- Tabs
- Accordion

## API Routes

Create API endpoints in `src/app/api/`:

```typescript
// src/app/api/hello/route.ts
import { NextResponse } from 'next/server'

export async function GET(request: Request) {
  return NextResponse.json({ message: 'Hello World' })
}

export async function POST(request: Request) {
  const body = await request.json()
  return NextResponse.json({ received: body })
}
```

**Access at:** `http://localhost:3000/api/hello`

## Environment Variables

Create `.env.local` for local development:

```bash
# Public variables (exposed to browser, must start with NEXT_PUBLIC_)
NEXT_PUBLIC_API_URL=https://api.example.com

# Private variables (server-side only)
DATABASE_URL=postgresql://...
API_SECRET_KEY=secret123
```

**Usage:**
```tsx
// Server Component or API Route - All env vars available
const dbUrl = process.env.DATABASE_URL

// Client Component - Only NEXT_PUBLIC_ vars available
const apiUrl = process.env.NEXT_PUBLIC_API_URL
```

## Testing Strategy

While no tests are currently configured, recommended setup:

```bash
# Install testing dependencies
npm install -D jest @testing-library/react @testing-library/jest-dom
npm install -D @testing-library/user-event
npm install -D jest-environment-jsdom
```

**Recommended structure:**
```
src/
├── components/
│   ├── Button.tsx
│   └── Button.test.tsx
└── app/
    └── page.test.tsx
```

## Build & Deployment

### Production Build

```bash
# Create optimized production build
npm run build

# Output:
# .next/static/    - Static assets
# .next/server/    - Server-side code
# .next/cache/     - Build cache

# Start production server
npm run start
```

### Deployment Platforms

**Vercel (recommended):**
- Zero configuration
- Automatic CI/CD from git
- Edge functions support
- Built-in analytics

**Other platforms:**
- Docker: Use `standalone` output mode
- Node.js server: Works with any Node.js hosting
- Static export: Add `output: 'export'` to `next.config.js` (loses some features)

### Build Configuration

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  // Enable React strict mode
  reactStrictMode: true,

  // For static export (if needed)
  // output: 'export',

  // Image domains (if using external images)
  images: {
    domains: ['example.com'],
  },
}

module.exports = nextConfig
```

## AI Assistant Guidelines

### When Adding Features

1. **Check if source files exist** - This repo may only have build artifacts
2. **Use Server Components first** - Only add `'use client'` when necessary
3. **Follow existing patterns** - Match the TypeScript, styling, and structure conventions
4. **Update this CLAUDE.md** - Document significant architectural decisions
5. **Consider performance** - Use dynamic imports, optimize images, minimize client JS

### When Debugging

1. **Check `.next/trace`** - Contains detailed performance metrics
2. **Review build artifacts** - Chunk files show what's actually bundled
3. **Verify TypeScript** - Run `npm run type-check` before committing
4. **Test in production mode** - Some issues only appear in production builds

### When Modifying Styles

1. **Use Tailwind utilities first** - Avoid custom CSS when possible
2. **Add to `globals.css` for global styles** - Keep organized by layers
3. **Use CSS modules for component styles** - `ComponentName.module.css`
4. **Respect the design system** - Use existing spacing, colors, and font variables

### When Creating New Routes

1. **Create in `src/app/` directory** - Follow App Router conventions
2. **Use `page.tsx` for pages** - Use `layout.tsx` for shared layouts
3. **Add proper TypeScript types** - Type params and searchParams
4. **Consider loading and error states** - Add `loading.tsx` and `error.tsx` files

### When Adding Dependencies

```bash
# Add to package.json
npm install <package>

# For dev dependencies
npm install -D <package>

# Always commit package.json and package-lock.json together
```

### Code Quality Checklist

- [ ] TypeScript types are properly defined (no `any`)
- [ ] Components use appropriate Server/Client designation
- [ ] Imports are organized (external, internal, types, styles)
- [ ] Tailwind classes are used for styling
- [ ] Images use Next.js Image component
- [ ] No console.logs in production code
- [ ] Proper error handling implemented
- [ ] Accessibility considered (semantic HTML, ARIA labels)
- [ ] Mobile responsiveness verified

## Common Pitfalls & Solutions

### Issue: "Cannot use hooks in Server Component"

**Solution:** Add `'use client'` directive at the top of the file

```tsx
'use client'

import { useState } from 'react'
// ...
```

### Issue: "Error: Cannot read properties of undefined (reading 'map')"

**Solution:** Add proper null checking and loading states

```tsx
// ✅ Good
{data?.items?.map(item => <div key={item.id}>{item.name}</div>)}

// ❌ Bad
{data.items.map(item => <div key={item.id}>{item.name}</div>)}
```

### Issue: Layout shift with custom fonts

**Solution:** Already handled by Geist font configuration with fallback metrics

### Issue: Slow development server startup

**Solution:** Turbopack is already configured (default in Next.js 15). If using older config:

```json
{
  "scripts": {
    "dev": "next dev --turbopack"
  }
}
```

## Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Next.js 15 Release Notes](https://nextjs.org/blog/next-15)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Radix UI Documentation](https://www.radix-ui.com/docs/primitives/overview/introduction)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)
- [Vercel Geist Fonts](https://vercel.com/font)

## Version History

- **Current State**: Next.js 15.3.2 with App Router, Turbopack, Geist fonts
- **Last Updated**: 2025-11-18
- **Node Version**: Requires Node.js 18.17 or later

---

**For Claude AI Assistants**: This document should be your primary reference when working with this codebase. Always follow these conventions and update this file when making architectural changes or adding new patterns.
