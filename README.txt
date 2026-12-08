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

Instagram feed — now wired up with your actual "Get Embed Code" snippet
from Curator.io (the earlier version used an ID that turned out not to be
the real one and 404'd — this one I fetched and confirmed returns a real
feed file, "The Bowling Lab / Default feed Layout", status 200). Should
just work now, but it's still worth a quick look once this is live, since
I can only confirm the feed script itself loads — not what it renders with
your actual Instagram posts behind it.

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
  - Did a full design pass across all 5 pages and fixed two more things
    I found while looking:
    1. 1:1 Coaching and Small Group had a big empty gap down the right
       side of the page on desktop — content was sitting in a container
       wider than it needed, so everything read as a narrow left-aligned
       column with dead space next to it, and the "Book a..." button at
       the top looked like it was floating in that empty space rather
       than belonging to the text next to it. Tightened the content width
       on those two pages so they read as an intentional, centered column
       (Club Programs and Video Analysis weren't affected — they already
       use the full width properly with real multi-column content).
    2. The small fine-print line under both Club Programs pricing boxes
       ("Discounts built into every tier...", "Only available to clubs
       who've...") was rendering in a colour almost the same as its own
       background — legible if you squinted, but functionally invisible
       at a glance. It was inheriting a text colour meant for dark
       backgrounds even though the pricing box itself is a light card.
       Darkened it to a proper readable grey, confirmed against both
       the Club Programs and 1:1/Small Group pricing boxes.
  - Removed the "4 / 70% / 7 days / $50" stats banner that sat right under
    the hero. On review it was mostly dead weight: "4 ways to work
    together" and "$50 / 7 days" were already said elsewhere (the hero
    text and the Video Analysis page), so the only stat actually doing
    work was the 70% win rate — and it was getting lost in a flat band
    with generous empty padding, in the prime spot right after the hero,
    making the page pause right when it should carry you into the offer
    grid. Moved that one real stat ("70% win rate as head coach, Wonga
    Park") into the About section as a new "As a coach" line, next to
    your existing playing-record stats, where it reads as earned
    credibility instead of a banner number with no context.
  - Email and phone number are now clickable everywhere they appear (the
    contact section and every page's footer) — tapping the email opens
    your mail app with a new message to Josh@thebowlinglab.com.au, tapping
    the phone number dials 0418 372 933. Previously these were just plain
    text.
  - Added a new "Latest from Instagram" section (homepage, just above
    Contact) wired to your real Curator.io embed code — see the note
    above.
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
