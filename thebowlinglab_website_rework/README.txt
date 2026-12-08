THE BOWLING LAB — HOMEPAGE REWORK
Changelog (most recent first)

[Restructure] Reordered the page so individual/group coaching leads, not club programs:
  Hero -> 1:1 Coaching -> Small Group -> Club Programs -> Video Analysis -> About
  - Split the old combined "1:1 & Small Group" section into two standalone sections.
  - 1:1 Coaching (id="one-to-one") fully rewritten: who it's for, how the hour runs
    (45 min coaching / 15 min video review), a 5-point inclusions list, a new
    testimonial from a parent of a junior bowler, and pricing of Outdoor $90 /
    Indoor $110 (net hire included) with a soft, non-numeric mention of a cash
    discount ("Ask about a discounted rate for cash payment") rather than
    printing $80 anywhere on the page.
  - New Small Group section (id="small-group") with its own pricing table
    (Outdoor 2p $130 / 3p $160, Indoor 2p $150 / 3p $180, net hire included
    on indoor).
  - Club Programs and Video Analysis content unchanged, just moved and
    renumbered (03 and 04).
  - Hero path cards reordered to Player / Parent / Club coach or president /
    Want quick feedback, with updated Player copy.
  - Pillar overview cards reordered to match (1:1 & Small Group / Club
    Programs / Video Analysis).
  - About section rewritten with Josh's playing record (left-arm opener,
    2nd XI Fitzroy Doncaster Victorian Premier Cricket, 2x Wonga Park bowling
    average, 1x RDCA competition bowling average) and an explicit line
    naming his day job as a paediatric occupational therapist. Real headshot
    photo kept in place.
  - Nav and footer links updated to include Small Group.

[Prior work, carried over]
  - Exact brand tokens pulled live from thebowlinglab.com.au (maroon/cream/
    Barlow Condensed system).
  - Fixed invisible pricing labels (cream-on-cream), invisible nav button
    text (CSS specificity), low-contrast pillar-card arrow links, doubled
    quotation marks on testimonials.
  - Added real Wandin Cricket Club head-coach testimonial and a 1st XI
    player testimonial (attributed by role only, pending confirmed
    permission to use a name).
  - Added Tuesday night in-season add-on pricing under Club Programs.
  - Added a $70 no-travel 1:1 rate (later removed when 1:1 pricing was
    rebuilt into the Outdoor/Indoor split above).
  - Added "Where did you hear about me?" field to the contact form.
  - Embedded a real headshot photo (base64) in the About section.
  - Defensive CSS: replaced flex `gap`-only spacing in the nav and footer
    with margin-based spacing as a fallback.
