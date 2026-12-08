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

IMPORTANT — before this goes near your live site:
Your real thebowlinglab.com.au uses a Formspree-connected contact form and
a Curator.io Instagram embed. Neither is wired up here — the contact form
on index.html is plain HTML with no backend. Don't drop this straight over
your live index.html without re-adding those two integrations, or send it
to whichever session has your GitHub repo connected so it can merge this
content in without losing them.

Changelog (most recent first)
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
    45 min coaching / 15 min video review split, inclusions list, a new
    parent testimonial, and Outdoor $90 / Indoor $110 pricing with a
    soft, non-numeric mention of a cash discount rather than printing $80.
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
