# Agent Note: The composer textarea is the glyph authority; the replay hide is scoped to unsummarized sessions

Status: implemented

English | [中文](2026-08-15-composer-text-layer-and-replay-visibility.zh.md)

## Problem

Two presentation defects made the composer's input box unusable in the field.

First, the visible characters were not the textarea's. The composer drew every glyph in a decoration backdrop layered BELOW a textarea whose own text was `color: transparent` — the caret and the selection belonged to the textarea, the readable text to the backdrop. That split is fragile exactly where it matters: a failure of the backdrop layer — an engine quirk, injected extension CSS, or a font-fallthrough miss — takes the characters away while the draft itself stays intact. Reported symptom: typing shows a single character (the rest of the draft is still sent, because the machine's draft is untouched).

Second, the composer is hidden while a session replays its history (`openState: 'loading'`, `composerPhase: 'blank'`) — the `settling` phase hides the seat (`visibility: hidden`) so the layout never flashes between the centered hero and the docked bar before the hero/docked choice is known. The hide applied to every session whose list summary had not PROVEN it blank (`summaryBlank !== true`), including sessions the list already knew were non-blank. A long session that reloads or reconnects therefore replays its whole history with the input box invisible — reported symptom: the text box is missing after the agent's reply, for the entire replay round-trip.

## Decision

The textarea is now the glyph authority. `.input` paints its own text (`color` and `-webkit-text-fill-color` resolve to `--dsw-alias-label-primary`), the DOM order puts the textarea FIRST inside the scrollport (textarea → backdrop → mirror), and the backdrop above it is transparent-text, painting only what the textarea cannot: chip cells, highlight ranges, and the ghost hint. The decoration offsets still ride the same wrapping grid because all three layers keep the shared font, padding, and wrap metrics. A native text control cannot lose its characters to a decoration-layer failure; the placeholder and disabled fills repeat through `-webkit-text-fill-color` so they keep their caption/tertiary colors.

The settling hide now fires only when the outcome is genuinely unknowable: `summaryBlank === undefined` (the list has no row for the session, or the list is still loading). A summary-proven non-blank session can only land docked, so hiding would only take the input away for the whole history round-trip — the same reasoning the existing summary-proven-blank exemption already applies to the hero outcome, mirrored for the docked outcome.

## Alternatives considered

**Keep the backdrop as the glyph layer and force the textarea visible on top of it.** The earlier field attempt: hide the backdrop (`display: none`) and paint the textarea's text. Rejected because hiding the backdrop deletes the chip cells, highlight ranges, and ghost hint that are the reason the two layers exist, and the visible layer stays just as fragile. The flip keeps the one-scrollport coupling ([composer text layers share one scrollport](2026-07-31-composer-text-layers-share-one-scrollport.md)) and only moves the visible glyphs to the textarea.

**Move the readable text into one plain layer (for example a `contentEditable` div).** This would delete the two-layer problem at its root, but replaces a native text control with an editable div that must re-implement caret, selection, IME, undo, paste, and spellcheck semantics. The flip keeps the textarea and keeps the native semantics.

**Keep the replay hide for every non-blank session (`summaryBlank !== true`).** The status quo. Rejected because the summary has already decided the docked outcome; the input box being unavailable for the whole replay of a long session is the larger defect, and the hero↔docked flash it guards against cannot happen for a session that is known to land docked.

**Drop the settling hide entirely.** Rejected: for a session the list has not summarized, the hero/docked choice is genuinely unknowable while it replays, and the centered-hero-to-docked-bar jump is exactly the flash the hide exists to prevent.

## Consequences

- The glyphs the user reads are the textarea's own text; decoration colors (claim-token warn, text-ref blue, hint caption, chip labels) paint above the textarea's glyphs and still render, because the backdrop now precedes the textarea in paint order.
- Selection highlight now sits under the backdrop's glyph pixels (the tint shows around the glyphs) instead of over them — the standard textarea look, not a regression.
- A summary-proven non-blank session shows the composer docked and usable throughout its replay. The remaining flash risk is a stale summary (the list says non-blank while the session is actually blank) — the same tolerance the summary-proven-blank exemption already accepts.
- The bundle change covers both CSS and DOM order, so an HMR hot-swap re-renders the composer with the new layering; a page reload always fetches the new rev.

## Testing

`input-bar.client.spec.tsx` asserts the layer order inside the scrollport (textarea first, backdrop second, mirror third) alongside the existing one-scrollport coverage, so the paint-order invariant that makes the textarea the glyph authority is pinned by a unit spec. `skeleton.client.spec.tsx` covers the replay-visibility matrix: a summary-proven non-blank session in `loading` keeps phase `active` with a visible textbox, a session with no list row still settles conservatively, and the summary-proven-blank exemption still opens straight into the hero.

Browser verification (headless Chrome against the live GUI) confirmed both behaviors end to end: typing renders the full draft through the textarea's own glyphs with the decoration layer on top, and reloading a non-running content session goes straight to `active` with the composer visible — no settling hide, no hero flash.
