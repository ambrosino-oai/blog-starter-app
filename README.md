# Blog Starter App

Next 15 + React 19 RC + TS + Tailwind 3. Markdown posts in `_posts`, statically generated.

## Run
pnpm install
pnpm dev

## Build
pnpm build
pnpm start

## Content
Add `_posts/*.md` with frontmatter: title, excerpt, coverImage, date ISO, author.name, author.picture, ogImage.url (optional preview). Assets in `public/assets/...`.

## Customize
Tokens/colors/type: `tailwind.config.ts`. Global styles: `src/app/globals.css`. Routes/layouts: `src/app`.

## Deploy
Vercel: https://vercel.com/new/clone?repository-url=https://github.com/vercel/next.js/tree/canary/examples/blog-starter&project-name=blog-starter&repository-name=blog-starter
