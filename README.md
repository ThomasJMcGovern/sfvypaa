# ValleyPAA

[Visit ValleyPAA](https://valleypaa.org/) · [Read the project story](https://teejmcgovern.com/work/valleypaa)

I designed and built a community website for young people in AA in the San Fernando Valley. Visitors can find meetings, browse events and read the newsletter. Volunteers can publish an update without waiting for a developer.

![ValleyPAA homepage with links to find a meeting and see upcoming events](https://teejmcgovern.com/studio/media/grid-valleypaa.webp)

## What happens if you open an event link a day late?

Someone shares a link in a group chat on Friday. You tap it on Sunday. The event has ended, but the link still has a job to do.

The page keeps the details, drops the RSVP button and points you to upcoming events. The calendar uses Pacific time, so a late evening in Los Angeles still counts as today.

- [How the calendar checks the date](https://github.com/ThomasJMcGovern/sfvypaa/blob/main/apps/web/src/lib/event-datetime.ts#L108-L119)
- [How the event page handles an old link](https://github.com/ThomasJMcGovern/sfvypaa/blob/main/apps/web/src/app/upcoming-events/%5Bslug%5D/page.tsx#L98-L184)

## Where the code lives

| Directory | Purpose |
| --- | --- |
| [apps/web](./apps/web) | Public site, calendar and event pages |
| [apps/admin](./apps/admin) | Publishing tools for volunteers |
| [packages/content](./packages/content) | Shared content definitions |

<details>
<summary>Development setup and maintainer notes</summary>

## Stack

- Next.js 16 App Router
- React 19
- Bun
- Tailwind CSS 4
- shadcn/ui
- Firebase Admin SDK + Cloud Firestore

## Design System

The public site implements the **VALLEYPAA design system** (DIY punk / photocopied zine,
authored in Claude Design): bone paper + near-black ink + safety orange, Anton poster
headlines, Public Sans body, JetBrains Mono for times and details, Permanent Marker for
decorative stamps only. Square corners, chunky ink borders, hard "stamp" shadows, and
grain/halftone/tape texture utilities live in `apps/web/src/app/globals.css`. Dark mode
("show poster at night") is toggled from the header and persisted in `localStorage`.
Punk Bill mascot knockouts live in `apps/web/public/assets/`.

Rules of the brand: headlines are ALL CAPS; meeting/event times, dates, and addresses
stay sentence-cased, high contrast, and often mono — never sacrifice legibility for
style. Both apps share the treatment; the admin keeps data calm and mono.

## Volunteer access and change history

Each volunteer signs in with an individual Google account. Admins can edit and publish content. Owners can also manage access. The audit log tracks changes made through the editor or command line.

Keep service credentials private. Use the emulator for local work and rotate any exposed credentials.

## Run Locally

```bash
bun install
bun run dev:web
```

Open `http://localhost:3000`.

For the admin portal (needs the Firebase Auth emulator + an owner seeded):

```bash
bun run emulators                                  # includes the Auth emulator
bun run content add-owner --email volunteer@example.org --env dev
bun run dev:admin:emu                              # admin against the emulators
```

Open `http://localhost:3001` and sign in with Google (the Auth emulator lets you add a
test account; use the email you seeded). Plain `bun run dev:admin` points at whatever
Firebase env vars are set — i.e. **production** if `apps/admin/.env.local` holds prod
creds — so use `dev:admin:emu` for safe local work.

## Useful Commands

```bash
bun run lint
bun run build
bun run build:web
bun run build:admin
```

## Environments (dev emulator vs prod)

There are two content environments:

- **dev** — the local Firebase emulator suite (Firestore `127.0.0.1:8085`, Storage
  `127.0.0.1:9199`, UI at `http://localhost:4040`). It uses the offline `demo-valleypaa`
  project, needs no credentials, and cannot touch the cloud. Data persists between runs
  in `.firebase/emulator-data/`.
- **prod** — the live Firebase project via service-account env vars.

The emulator suite (Firestore 8085, Storage 9199, Auth 9100, UI 4040) runs on the
offline `demo-valleypaa` project and cannot touch the cloud.

```bash
bun run emulators        # start the emulator suite (needs JDK 21+, e.g. brew install openjdk)
bun run dev:web:emu      # public site against the emulators
bun run dev:admin:emu    # admin against the emulators (incl. the Auth emulator)
```

Plain `dev:web` / `dev:admin` use whatever Firebase env vars are set (i.e. prod creds
from `.env.local`, or nothing). Emulator mode is authoritative — it ignores any real
service-account creds that happen to be present and stays on `demo-valleypaa`.

### Content & admin CLI

Create and inspect content, and bootstrap the admin allowlist, from the terminal:

```bash
bun run content seed --env dev          # sample punk content into the emulator
bun run content clear-events --env dev  # delete all emulator events
bun run content list --env dev
bun run content create-event --env dev \
  --title "Newcomer Night" --date 2026-06-25 --time "7:00 pm" \
  --location "Canoga Park Alano Club" --summary "First time? This one's for you." \
  --publish                              # omit --publish to save a draft

bun run content create-social-post --env dev \
  --title "Beach bonfire" --caption "Sundown speaker, s'mores, the one LA beach where fires are legal." \
  --date 2026-06-08 --image "https://images.unsplash.com/photo-..." --publish
  # --image is required to publish; --instagram defaults to the @valleypaa profile

bun run content add-owner --email volunteer@example.org --env dev    # seed/restore an owner
bun run content list-admins --env dev
bun run content remove-admin --email volunteer@example.org --env dev
```

Production writes require authorization and an explicit confirmation flag. Use the development emulator for sample content. The CLI records who made each change.

## Firebase

The shared content package reads and writes Firestore and Storage through Firebase Admin SDK.
Set these environment variables in Vercel for both apps:

- `FIREBASE_PROJECT_ID`
- `FIREBASE_CLIENT_EMAIL`
- `FIREBASE_PRIVATE_KEY`
- `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` or `FIREBASE_STORAGE_BUCKET`

The public app also uses:

- `SFVYPAA_REVALIDATE_SECRET`

The admin app also uses:

- `SFVYPAA_REVALIDATE_SECRET`
- `SFVYPAA_PUBLIC_SITE_URL` (optional; defaults to `https://valleypaa.org`)
- `SFVYPAA_AUDIT_WEBHOOK_URL` (optional; Slack/Discord incoming webhook for the
  append-only audit copy)
- `NEXT_PUBLIC_FIREBASE_API_KEY`, `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`,
  `NEXT_PUBLIC_FIREBASE_PROJECT_ID` — client config for Google sign-in (public values)

Before the admin can accept sign-ins, enable **Google** as a provider in the Firebase
console (Authentication → Sign-in method) and add `admin.valleypaa.org` + `localhost` to
the Authorized Domains list.

The Storage bucket is used by the admin app for event image uploads.
The shared revalidation secret lets admin refresh public newsletter pages after publishing.

Firestore and Storage rules (`firestore.rules`, `storage.rules`) deny all client
access — the `admins`, `audit_log`, and content collections are written only through the
Admin SDK behind the per-person admin gate.

## Launch Content

Static operational details are centralized in `apps/web/src/lib/site.ts`:

- meeting schedule
- Instagram link
- contact link
- image credits

Events and newsletters are published through the admin portal and loaded from Firestore.
The admin settings page controls whether the public homepage shows the curated Instagram Socials section.

## Routes

Public site (no password gate — publicly accessible):

- `/` homepage hub
- `/get-involved` committee and service page
- `/upcoming-events` hosted and co-hosted events page
- `/newsletters` published newsletters
- `LA YP Meetings` nav item opens the Los Angeles Central Office young people meeting search

Admin portal:

- `/access` sign-in
- `/` dashboard
- `/events` event publisher
- `/newsletters` newsletter publisher

## Deploy

The public Vercel project is `valleypaa`. The root `vercel.json` builds `apps/web`.

The admin Vercel project is `valleypaa-admin`. Set `VERCEL_SCOPE` to your authorized team slug before running these commands from the repository root.

```bash
vercel link --yes --project valleypaa-admin --scope "$VERCEL_SCOPE"
vercel pull --yes --environment=production --scope "$VERCEL_SCOPE"
vercel build --prod --scope "$VERCEL_SCOPE" --local-config vercel.admin.json
vercel deploy --prebuilt --prod --scope "$VERCEL_SCOPE" --local-config vercel.admin.json
```

`admin.valleypaa.org` should point to Vercel with an `A` record for host `admin` and value `76.76.21.21`.

</details>
