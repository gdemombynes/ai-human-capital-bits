AI & Human Capital Bits — archive website
=========================================

WHAT'S HERE
  index.html            The complete site (all 30 editions, searchable). Self-contained.
  assets/img/           Figures extracted from the bulletins
  assets/editions.json  Structured bulletin data (used to build the page; kept for reuse)
  LINK-AUDIT.md         How every link was de-proxied and verified

HOW TO RUN
  Option A — just open it:
    Double-click index.html. Everything works directly from the file,
    including search and images. (Fonts load from Google Fonts when online;
    offline, the site falls back to system fonts.)

  Option B — serve it (nicer URLs, required by some browsers' stricter settings):
    From this folder, run one of:
      python3 -m http.server 8000        (then visit http://localhost:8000)
      npx serve .

  Option C — publish it:
    Drag this whole folder onto https://app.netlify.com/drop
    or point any static host (Cloudflare Pages, S3, etc.) at it.

NOTES
  - All links open the original public sources; the corporate proxy
    (MCAS) prefixes from the source PDF were stripped.
  - Two World Bank–internal SharePoint links and three newsletter-tracking
    redirect links only resolve for World Bank staff (see LINK-AUDIT.md).
