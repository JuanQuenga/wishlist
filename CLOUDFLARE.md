# Cloudflare deployment

Run these commands from this directory. The production Worker is `juan-wishlist`. Supply the production build variables from your secret manager or shell before building. Local development values can point a production build at a test backend.

The public build variables are `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `NEXT_PUBLIC_CONVEX_URL`.

Next.js also needs `CLERK_SECRET_KEY` during the build. Keep it server-only.

The Worker also uses these server-side settings and secrets via Wrangler. Keep their values out of source control.

`CLERK_SECRET_KEY`

```sh
bun run build:cf
bun run deploy:cf
```

The deploy command preserves existing Worker secrets. When changing a public value, update the corresponding Worker binding and rebuild the client. Verify the live domain after deployment. To roll back the Worker, use `bunx wrangler@4 rollback --name juan-wishlist`. This leaves DNS and the backend unchanged.
