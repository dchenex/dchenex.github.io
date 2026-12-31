# Scrolling version, for when the list gets long

This branch is a mockup of the landing page with 25 rows. It is not live. The live page is `index.html` on `main`.

The design is the same as the live page. The only difference is that the page scrolls. Rows 8 to 25 are placeholders.

## When to switch

Switch when the list no longer fits on one screen, on a phone or a computer. The live page has 7 rows.

## How to switch

1. Work on `main`. Don't merge this branch, because that would publish the placeholder rows.
2. In `index.html`, add this line just before `</style>`:

   ```css
   main{justify-content:flex-start;gap:clamp(28px,6vh,64px)}
   ```

   It keeps a steady gap between the big title and the list.
3. Add each new project by copying an existing `<li>` row and changing its icon, name, description and links.
4. Put the favorites first. Only the first 8 to 10 rows show before scrolling.
