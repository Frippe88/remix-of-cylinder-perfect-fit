<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.
<!-- LOVABLE:END -->

- All cylinder math lives in src/lib/cylinder.ts (pure, tested); UI only calls it. Why: deterministic, extendable, testable.
- Office mode uses A/B/C (B outside, C inside, B+C=A, resolved in office-fittings.ts) and one shared fitting list with per-fitting placement (outside/inside/both). Office measurement offsets are catalogued in src/lib/office-fittings.ts; cylinder.ts converts base measures plus offsets into effective depths shared by results and saved doors. Why: measured mode stays unchanged and all downstream calculations use the same depth.
- Optional door fittings, eligibility, combined fitting/ring formatting and aggregation live in the project model, separate from cylinder calculations; grouped rings are excluded from standalone ring totals. Why: all exports share the same material accounting without changing fit math or invalidating older saved projects.
- Results presentation lives in src/components/cylinder-results.tsx, with progressive disclosure per side; keep every computed combination accessible without duplicating the recommendation in the alternatives. Why: double-cylinder results must remain scannable without changing the calculation rules.
- Manufacturer manual PDFs are proxied via /api/public/manual/$id (fixed per-lock allowlist in src/lib/lock-cases.ts) and rendered in-app with pdfjs-dist on /manual/$id. Why: mobile webviews show blank pages for external PDFs, and the allowlist stops arbitrary URL proxying.
- Lock-case product photos map by lock id in src/lib/lock-images.ts (CDN assets from official manufacturer sources). Why: keeps catalog data and image pointers separate.
- Sitemap is router-derived: src/lib/sitemap.ts + src/routes/sitemap[.]xml.ts; every route declares staticData.sitemap, guide slugs come from GUIDES. Why: new pages/guides appear automatically.
- Offline support: vite-plugin-pwa generateSW (sw.js in dist/client), registered only via src/lib/register-sw.ts which refuses dev/preview/iframe. Why: preview must never get a stale service worker.
- Pro (/pro) requires sign-in via Lovable Cloud auth (email+password, Google); the free calculator at / stays account-free. Gate is inline in src/routes/pro.tsx via src/hooks/use-auth.ts. Why: keeps /pro SEO-public and the free tool frictionless.
- Pro billing: Stripe subscriptions via src/lib/payments.functions.ts, webhook at src/routes/api/public/payments/webhook.ts writes public.subscriptions; pricing rules in src/lib/subscription.ts (tested). Why: one source for prices and access checks.
- Company licenses are self-service: buyer picks seats on /foretag, one Stripe price per tier (chosen server-side from seat count); the webhook creates/updates public.companies from subscription metadata (kind=company), and seat changes swap price+quantity via updateCompanySeats. Why: no manual approval step, company access follows the paid subscription.
- Company invite links use a resettable token in public.company_invites (admin-only RLS), redeemed server-side by joinCompanyByLink; the seat trigger locks the company row. Why: one link for many technicians without exposing or permanently fixing the company id.
- Ett konto = en aktiv inloggning: src/components/single-session-guard.tsx claims JWT session_id in public.active_sessions; older devices sign out locally. Why: stops account sharing.
- Copied text (single door and project lists) is built from extenderParts in src/lib/project.ts and screwCopyText in src/lib/cylinder.ts: parts only, comma-separated, no mounting instructions; on-screen and PDF keep the full screw text. Why: copies are pick lists, and plus signs trigger Apple Notes math colouring.
