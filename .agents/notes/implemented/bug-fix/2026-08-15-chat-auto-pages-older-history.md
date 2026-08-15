# Agent Note: The chat transcript auto-pages older history at the window top

Status: implemented

English | [中文](2026-08-15-chat-auto-pages-older-history.zh.md)

## Problem

The transcript renders a window of the session log, paged at 50 messages per request (server `paginate` cuts at message-group boundaries so a page never opens mid-reply). For a long session the window covers only the recent tail, and everything older — including the first exchanges of the conversation — sits behind a "Load earlier" button at the top of the flow. Each click fetches one more page and the button is the only path into the past. A reader who scrolls up through the conversation hits the window edge and must stop reading to go hunt the button; for a session with hundreds of messages that is many clicks, and the conversation reads as if its older parts are missing.

## Decision

Scrolling to the top of the loaded window pages the next older chunk in automatically. The scroll handler in ChatView now triggers the same anchored `loadOlder` path the button uses when a READER scroll puts the window's `scrollTop` within `OLDER_PAGE_EDGE` (48px) of the top while `hasMore` is true and no request is in flight. The trigger is guarded by reader attribution (the observed-top ledger that distinguishes reader input from programmatic writes), so a prepend's own position restore can never re-trigger itself, and by the `loadingOlder` flag, so a page in flight is not re-requested by further top scrolls. The existing anchored-prepend layout effect keeps the row under the reader fixed across the prepend, so the reader's place in the conversation does not jump. The button remains mounted as the keyboard/pointer path and as the fallback when the window does not overflow (a reader cannot scroll a box that fits).

## Alternatives considered

**Raise the page size.** Fewer clicks, but the same hard stop at the window edge — the conversation still reads as cut, just further in, and a larger page makes every `loadOlder` fetch and assembler rebuild heavier. Auto-paging keeps the page size and removes the stop.

**Auto-load the whole history on open.** Removes the stop entirely but turns the initial open into a full-history download and assembler replay for every session, including the small ones that never need it, and drops the memory bound the window exists to provide.

**Wire the trigger into the button only.** The status quo: functional but invisible — a reader scrolling up has no affordance that more history exists until they reach the edge and search for the button.

## Consequences

- A reader can scroll continuously from the transcript tail back through the entire conversation; each window edge fetch is a normal paged request, identical to a button click.
- The window's memory bound is unchanged: the client still holds the events it has received and fetches older ones on demand only.
- The paging button stays; the auto-trigger is purely additive and cannot fire for programmatic writes or for a box that does not overflow.

## Testing

`chat-view.client.spec.tsx` covers the trigger matrix: a reader scroll to the window top pages in exactly once; an in-flight page suppresses further top scrolls; a settled window pages again; no `hasMore` means no auto-page; and a programmatic write to the top (no reader attribution) never pages. `chat-scroll-contract.e2e.ts` encodes the new browser contract: wheeling to the window top auto-pages (each reach consumes one page), the concurrent-arrival scenario drives the held history request from the wheel instead of the button, and the whole-log-load scenario reaches turn 1's marker by wheeling alone, with the button gone once no page remains. Browser verification against the live GUI: scrolling the transcript to the top of a long session's window loads the older page automatically, with the reader's anchor row held in place.
