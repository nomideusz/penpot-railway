# Deploy and Host Penpot on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/penpot-production?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=penpot-production)

[Penpot](https://penpot.app/) is the open-source design and prototyping platform, the self-hostable alternative to Figma: vector design, components and variants, design tokens, flex and grid layout, interactive prototypes and real-time multiplayer editing, with an inspect mode that hands developers CSS, SVG and HTML. Files use open standards (SVG, CSS) and you can import your Figma work. This template runs the official Penpot images, pinned, with Postgres, Valkey and a Railway bucket for every uploaded image, font and thumbnail.

## About Hosting Penpot

The stack is six services and a bucket: Penpot (the web app), Backend, Exporter, Admin-Console, Postgres, Valkey, and the Assets bucket.

- **Upstream's own images, pinned.** `penpotapp/frontend`, `penpotapp/backend`, `penpotapp/exporter` and `penpotapp/admin-console` at a fixed release (2.20.2), not the moving `latest` tag. Upgrading is bumping the four tags together.
- **Assets in a Railway bucket.** Upstream's compose file shares one disk between the web server and the backend; Railway services cannot share a volume, so uploads go to S3 instead. The backend stores objects in the bucket and answers each request with a short-lived signed URL, which the Penpot web server fetches and streams back. Browsers only ever talk to your Penpot domain.
- **Migrations on every boot.** The backend migrates the database at start-up and Railway's health check on `/readyz` only passes once it is connected to Postgres and Valkey.
- **Survives redeploys of any service.** The web server proxies `/api`, `/assets` and websockets to the backend and exports to the exporter over the private network, re-resolving their addresses while it runs, so redeploying the backend never leaves the web app pointing at a dead address, and the web app can start before the others.
- **Exports work out of the box.** The Exporter runs a headless browser that renders PNG, JPEG, SVG and PDF exports from the web app over the private network.
- **Generated secrets.** `PENPOT_SECRET_KEY` (sessions, invitations, the exporter's key), the database password and the Valkey password are generated for each deployment. Upstream's compose file ships a publicly known `change-this-insecure-key`.

## Common Use Cases

- A self-hosted Figma replacement for a product or agency design team
- Design systems with shared libraries, components and design tokens
- Clickable prototypes to share with clients and stakeholders by link
- Design-to-code handoff: developers inspect CSS, SVG and measurements in the browser

## Dependencies for Penpot Hosting

- Postgres 17 (included, private network only)
- Valkey 8, Redis-compatible (included, private network only, used for real-time notifications)
- A Railway Storage Bucket (included) for uploaded media, fonts and thumbnails

### Deployment Dependencies

- [Penpot self-hosting documentation](https://help.penpot.app/technical-guide/getting-started/)
- [Penpot configuration reference](https://help.penpot.app/technical-guide/configuration/)
- [Penpot on GitHub](https://github.com/penpot/penpot)
- [Template source on GitHub](https://github.com/two-workspaces/penpot)

### Implementation Details

**Sign up, then close registration.** Open the Penpot service's Railway domain and create your account; email verification is off (`disable-email-verification`) because Railway only allows outbound SMTP on the Pro plan. Registration is open to anyone who finds the URL, so once your team has signed up add `disable-registration` to `PENPOT_FLAGS` on the **Backend** service (the web app and exporter read the same value) and redeploy all three. Teammates can still join through invitations. Penpot has no instance-wide admin: every user owns their own teams and projects.

**One place to configure.** `PENPOT_FLAGS` and `PENPOT_PUBLIC_URI` live on the Backend service; the Penpot and Exporter services reference them. See the [list of flags](https://help.penpot.app/technical-guide/configuration/#penpot-configuration) for login with Google, GitHub, GitLab, OIDC or LDAP.

**Custom domain.** Add it to the Penpot service, then set `PENPOT_PUBLIC_URI` on Backend to `https://your-domain`.

**Email (optional).** For invitations by email, password resets and verification, add `PENPOT_SMTP_HOST`, `PENPOT_SMTP_PORT`, `PENPOT_SMTP_USERNAME`, `PENPOT_SMTP_PASSWORD`, `PENPOT_SMTP_TLS` (or `PENPOT_SMTP_SSL`) and `PENPOT_SMTP_DEFAULT_FROM` to Backend, and add `enable-smtp` to `PENPOT_FLAGS`. Without SMTP you can still invite people to a team and share the invitation link.

**Back up.** Postgres holds every design file; the bucket holds images, fonts and thumbnails. Losing `PENPOT_SECRET_KEY` only logs everyone out.

**Admin Console.** Penpot 2.19 made the Admin Console part of the standard setup, so the template runs it as its own service on the private network. It is served at `/admin-console/` on your Penpot domain (the web server proxies it) and uses the Penpot login, so there is no extra password. It shares the backend's Postgres (its tables live in the `nitrate` schema) and derives its shared key from `PENPOT_SECRET_KEY`. Organizations and team-wide permissions in it are part of Penpot's paid Enterprise plan; plain Penpot works the same without them. To drop it, add `disable-admin-console` to `PENPOT_FLAGS`, delete the Admin-Console service and clear `PENPOT_ADMIN_CONSOLE_URI` on Backend and Penpot.

**Not included.** Upstream's optional MCP server (AI-assistant integration) is not part of this template, keeping it lean.

**Upgrading from 2.18.** A deploy made before 2.19 has no Admin-Console service. Add one from the `penpotapp/admin-console:2.20.2` image with the variables listed on this template's Admin-Console service, set `PENPOT_ADMIN_CONSOLE_URI` to `http://${{Admin-Console.RAILWAY_PRIVATE_DOMAIN}}:3000` on Backend and Penpot, then move all four images to the same 2.20.2 tag. Or add `disable-admin-console` to `PENPOT_FLAGS` and skip it.

**Upgrading from 2.19.** Move all four `penpotapp` images to 2.20.2 together; the backend migrates the database on its first start. One case to know about: a `.penpot` file that was exported by Penpot 2.20 (for example from Penpot's own cloud) and imported into your 2.19 may stop opening after the upgrade with "invalid file data". Import the original `.penpot` file again to fix it.

**Resources.** Measured on Railway with 2.20.2: backend (a JVM, heap capped at 1 GB by `JAVA_OPTS` on Backend) 1.1-1.4 GB, exporter 0.8-1 GB at rest and up to ~2 GB while it renders exports (2.19 used about 0.4 GB at rest), the Admin Console about 160 MB, Postgres about 150 MB, the web server 50-110 MB and Valkey under 20 MB: roughly 2.5 GB for the stack, up to ~3.8 GB while exporting. That needs the Hobby plan; it does not fit the Trial plan's 512 MB per service.

## Why Deploy Penpot on Railway?

Railway is a singular platform to deploy your infrastructure stack. Railway will host your infrastructure so you don't have to deal with configuration, while allowing you to vertically and horizontally scale it.

By deploying Penpot on Railway, you are one step closer to supporting a complete full-stack application with minimal burden. Host your servers, databases, AI agents, and more on Railway.
