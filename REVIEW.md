# Review rules

Kontrast's Review button puts this file in the review prompt. It decides what counts as a finding on LineiQ's website. Keep it short: every line is read on every review. The code review reads everything here but `## Security`; the security review reads `## Security` first, then the rest.

## What counts as a finding

Report a finding only when all four hold:

1. This branch introduced it. A problem already on `master` is not reported.
2. It cites the `file:line` in the changed code where it happens.
3. It names a concrete trigger (a visitor's click or input, a language, a screen width, an address) and the wrong result that follows.
4. You checked it against the code: a claim about a function cites that function, not a guess from its name.

No finding is better than a doubtful one. Report everything as category `correctness` (or `security`).

## Realistic use

A public marketing site on Vercel, in English (the plain address), Hungarian (`/hu`) and German (`/de`), read by prospects on phones and desktops. It has no database and no sign-in; its one form sends an enquiry email. Don't report scale nobody reaches or inputs the pages can't produce.

## Do not report

- What `npm test`, `npx tsc --noEmit`, `npm run lint` or `npm run build` reports. This repo has no PR check, so they are run before every push.
- Style, naming, refactors, comments, missing tests, animation or performance nobody would notice.
- The contact route answering "sent" to a submission its spam trap drops: that silence is deliberate (`src/app/api/contact/route.ts`).
- The Next.js block in `AGENTS.md`, and the dev-server logs at the root.
- Fix suggestions: describe what goes wrong.

## Always check

- **Three languages, one site.** A text a visitor reads lives in the dictionaries (`src/app/i18n/dictionaries/`) for all three languages; a sentence written straight into a component, or added to one language only, is a finding. A page's address, alternates and sitemap entry follow `src/app/i18n/routing.ts`.
- **Retired addresses keep working.** A page or service slug that is renamed or removed without a redirect (`serviceRedirects.ts`, `next.config.ts`) is a finding.
- **The catalogue follows the vault.** `src/app/data/services.ts` mirrors the vault's Service Delivery: the five listed categories, in its order. Content Management is unlisted and never appears. A page, text or redirect that shows it, or a price or offer the vault's Pricing Model does not publish, is a finding.
- **The legal pages are the vault's notices.** `src/app/data/legal/` holds one text per language and one version and date per document (`LEGAL_VERSIONS`). A legal text changed in one language only, or without its version and date moving, is a finding.
- **Issue links**: `Closes`, `Fixes` or `Resolves` with an issue reference in a commit, PR body or generated text is a finding; the rule is `Refs Lineiq-Website#N`. `gh` calls name `-R christopherkondora/Lineiq-Website`.

## The issue

When the prompt includes the issue, it says what the change is meant to do. Don't flag intended behaviour. Report a gap only when the code plainly contradicts an explicit acceptance criterion, and quote it.

## Second review

When the prompt lists previous findings, report one again only if it isn't fixed. Report a new finding only if it would break behaviour or open a security hole.

## Known false alarms

One line per finding a founder dismissed as wrong, so it isn't raised again. None yet.

## Security

This repository is public: everything committed is readable by anyone, history included. The site has no database and no login; its secrets are the email provider's key and the form's addresses, set on Vercel. Report as `security`, critical unless the path needs a founder's own mistake:

- **Nothing private is committed.** A key, token, `.env` file, internal note, prospect or partner name, unpublished price or a real person's contact details in any file (code, test, script, image, log) is critical. Name the file and the kind, never the value. Tests use made-up people on reserved domains (`example.com`).
- **Secrets stay on the server.** `RESEND_API_KEY`, `CONTACT_FROM` and `CONTACT_TO` are read only in server code (`src/app/api/`). A secret in a `NEXT_PUBLIC_` variable, in a client component (`"use client"`) or in a response is critical.
- **The contact form is a public door.** Anyone can post to `/api/contact` without the page. The server checks every field itself: the answers against the lists the form renders from, the email's shape, the note's length. The email goes out as plain text, and the visitor's address only as the reply-to. A field used without that check, a value put into HTML, a header or the recipient, or the spam trap weakened or removed is a finding.
- **Errors say little.** The visitor gets a short code; the server log gets what failed, never the visitor's email, company or note.
- **No raw HTML from data.** `dangerouslySetInnerHTML` carries only fixed code written in the repo (the intro script). With any text from a dictionary, a URL, a cookie or a visitor it is a finding.
- **The privacy notice tells the truth.** A new cookie, browser storage entry, tracking script, embed, font or other service that receives a visitor's data, without the privacy notice in all three languages saying so, is a finding.
- **Redirects stay on this site.** A redirect or link whose target comes from the request (a query, a cookie) and can lead off the site is a finding.
