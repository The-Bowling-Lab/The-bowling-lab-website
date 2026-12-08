THE BOWLING LAB — MULTI-PAGE REWORK

Structure
  index.html            Homepage / hub — hero, stats, 4-offer overview,
                         who it's for, testimonials, about, contact form.
  one-to-one.html        1:1 Coaching — its own landing page
  small-group.html        Small Group — its own landing page
  club-programs.html      Club Programs — its own landing page
  video-analysis.html     Video Analysis — its own landing page

Each offer now has its own standalone page (same copy, pricing and
testimonial that were on the homepage section — nothing new was invented
for these pages, just given room of their own). Every page shares the same
nav, footer and a "← Back to all services" link, and ends with a small
"Looking for something else?" row linking to the other three offers.

The homepage no longer carries the full detail for each offer — it's now
a hub: a 4-card overview (01 1:1 Coaching · 02 Small Group · 03 Club
Programs · 04 Video Analysis) that links out to each dedicated page, plus
the shared About and Contact sections (kept in one place rather than
repeated on every page).

Instagram feed — added a new "Latest from Instagram" section (just above
the contact section) wired to your Curator.io feed (feed_yj0w4vdp). One
thing to flag honestly: you gave me the dashboard URL for that feed
(app.curator.io/curate/...), not the literal "Get Embed Code" snippet from
Curator's dashboard. I've built the embed using Curator's documented
default widget code and the feed ID pulled out of that URL, which should
be correct, but I couldn't load cdn.curator.io from here to confirm it
actually pulls your real posts (same network restriction as the Formspree
test below). Please check this section once the site is live — if it
doesn't show your posts, go into your Curator.io dashboard, click "Get
Embed Code" on that feed, and send me the exact snippet it gives you and
I'll swap it in directly.

Contact form — now wired up to your Formspree endpoint
(https://formspree.io/f/xpqeypbl). It submits in the background (no page
reload), shows "Thanks — got your enquiry..." on success or a plain-English
error if something goes wrong, and needs nothing else from you. I couldn't
test-submit it live from my end (my own sandbox's network rules block
outbound calls to formspree.io), so do one real test enquiry yourself once
this is live and check it lands in your Formspree dashboard / inbox —
Formspree sometimes asks you to confirm the very first real submission
from a new site before it starts delivering automatically.

Changelog (most recent first)
  - Added a new "Latest from Instagram" section (homepage, just above
    Contact) wired to your Curator.io feed (feed_yj0w4vdp) — see the note
    above about verifying it once live.
  - Wired the contact form up to your real Formspree endpoint
    (https://formspree.io/f/xpqeypbl). Submits via background fetch with
    an inline "Thanks, got it" / error message — no page reload, no
    redirect to a Formspree page.
  - Added a working mobile menu. Below 900px the nav used to just make
    every link disappear with nothing to replace them — now there's a
    proper hamburger icon that opens a dropdown with all the nav links,
    animates to an X when open, and closes itself after you tap a link.
  - Added a proper favicon (maroon rounded square, cream "B") — the
    browser tab/bookmark icon, plus the icon used when someone adds the
    site to their phone's home screen. The live site currently has none.
  - Removed hardcoded "pre-season" wording from the hero, the top
    announcement bar, and the contact section's fine print, replacing it
    with copy that reads fine whether it's pre-season or in-season — so
    the site doesn't go stale the moment the season starts.
  - Tightened two call-to-action button labels so it's clear what you're
    booking before you click: "Book a session" → "Book a 1:1 session" on
    the 1:1 Coaching page, and → "Book a small group session" on the
    Small Group page (the homepage and other pages keep the generic
    "Book a session", since they point at more than one offer).
  - 1:1 Coaching's session-structure section reworded from a rigid
    "45 min coaching / 15 min video review" split to "Live coaching, not
    just bowling" / "A proper look at the video" — making clear the
    conversation and feedback happen throughout the session, not just in
    a bolted-on review segment at the end.
  - Split into 5 pages: each offer (1:1 Coaching, Small Group, Club
    Programs, Video Analysis) now has its own URL, linked from a 4-card
    hub section on the homepage and from a shared nav/footer across every
    page. No new claims or policies were invented for the standalone
    pages — same content as before, just given its own page.
  - Updated hero/stats copy from "three ways" to "four ways" now that
    1:1 Coaching and Small Group are listed separately.
  - Split "Who it's for" into 4 groups to match (was 3, combining 1:1 and
    Small Group).
  - Nav logo now links back to the top of the page / homepage.
  - 1:1 Coaching Indoor pricing row now reads "travel and net hire
    included" to match the Outdoor row's wording.
  - 1:1 Coaching restructured with a full breakdown: who it's for, the
    inclusions list, a new parent testimonial, and Outdoor $90 / Indoor
    $110 pricing with a soft, non-numeric mention of a cash discount
    rather than printing $80.
  - New Small Group offer, split out from 1:1 with its own pricing table
    (Outdoor 2p $130 / 3p $160, Indoor 2p $150 / 3p $180).
  - About section rewritten with Josh's playing record and his day job as
    a paediatric occupational therapist. Real headshot photo kept in place.
  - Carried over from earlier passes: exact brand tokens pulled from the
    live site, fixed invisible pricing labels and nav button text, fixed
    low-contrast pillar-card links, fixed doubled quotation marks on
    testimonials, added the real Wandin Cricket Club testimonials, added
    Tuesday night in-season add-on pricing, added "Where did you hear
    about me?" to the contact form, defensive CSS for flex-gap spacing.
