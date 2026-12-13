# Sprint 004 — CV as the one-page PDF

Status: done   Updated: 2026-12-13

## Outcome

A visitor who clicks CV in the About section gets the current one-page CV as a PDF, in the same
tab. The PDF carries no email address. The old markdown CV, which did, is gone from the site.

## Acceptance criteria

- [x] CV is a same-tab link to `/cv/leif_naess_cv.pdf` (`About.test.ts`, `BriefDialog.test.ts`)
- [x] `pdftotext public/cv/leif_naess_cv.pdf - | grep @` matches nothing
- [x] `npm run check` green; the build copies the PDF to `dist/cv/`
- [x] Live: `https://justresults.no/cv/leif_naess_cv.pdf` serves the PDF after the merge (301 to
  www, then 200 `application/pdf`, byte-identical to `public/cv/`; the live bundle carries the
  link and not the old CV text)

## Scope / non-goals

- In: the PDF, the link, removing `src/lib/cv_onepager.md`.
- Out: removing the now-unused `openBriefHtml` dialog path; versioned PDF filenames.

## Approach

PDF rendered from `~/projects/cv/cv_leif_naess_2026-12_web.md` (the sent CV minus the email
line) and copied to `public/cv/`. `.gitignore` ignores `*.pdf`, so the file gets an exception.

## Verification

Gate: 14 files, 103 tests passed. Adversary review: GO, no blockers or majors.

## Decisions & learnings (living log)

- 2026-12-04: a link, not the brief dialog. The in-page renderer has no nested lists or line
  breaks, so the CV would have rendered worse than the PDF.
- 2026-12-04: `public/` files are not content-hashed. A future swap of the CV in place may be
  served stale for a while (the 4h cache in the README is UNVERIFIED against live headers).
- 2026-12-04: the old CV is removed, not kept beside the PDF, because it carried the email
  address the PDF was made to leave out.
- 2026-12-05: CV replaced with the revision that links the public repos (claude-vm-standard,
  proxmox-estate, ops-pred, agentic-guardrails, agent-value, aios); body 11pt, bullets 10pt; no
  email (`pdftotext | grep @` = 0), one page. Same filename, so the cache note above applies.
- 2026-12-13: CV replaced again: the aios repo is private, so its link became "private, shown on
  request". No email, one page. The 2026-12-05 revision never reached the live site: the Cloudflare
  Pages check on ac678b2 still read "in progress", and www served the 2026-12-04 PDF.
- 2026-12-13: CV wording: the aios line now says "a personal knowledge store". No email, one page.
  The revision before it (#18) was checked live: byte-identical to `public/cv/`.
- 2026-12-13: CV wording: "nine-VM estate" became "cut from 11 VMs to 5", the count since the
  December consolidation. No email, one page.
- 2026-12-04: a live check must follow redirects. The apex 301s to www, so a plain `curl` on
  justresults.no read as "not deployed" when the PDF was already served.
