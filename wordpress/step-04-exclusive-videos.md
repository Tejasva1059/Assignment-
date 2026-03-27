# Step 04 - Exclusive Videos Section (Elementor Free)

Build only the Exclusive Videos section in this step.

## Goal

Create a Pinkvilla-like video block with:

- Section heading: `Exclusive Videos`
- Grid cards with image, category label, title, and short meta line
- Responsive behavior:
  - Desktop: 4 columns
  - Tablet: 2 columns
  - Mobile: 1 column

## A. Add Section Container

1. In **Home page (Elementor)**, add a new section below Celebrity Style.
2. Section settings:
   - Content width: `Boxed`
   - Max width: `1140px`
   - Top/Bottom padding: `40px`
   - Background: `#fff1f7` (light tint)
   - Optional top and bottom border: `1px solid #f0d7e1`

## B. Add Heading Row

1. Add inner container with 2 columns.
2. Left: Heading widget `Exclusive Videos`.
3. Right: link text `Watch now`.
4. Style:
   - Heading color: `#1f1720`
   - Heading size: `34px` desktop, `28px` tablet, `24px` mobile
   - Link color: `#c3134f`
   - Bottom spacing: `20px`

## C. Add Videos Grid Widget

Use **EA Post Grid** (or Elementor Posts widget if EA not available).

1. Query:
   - Source: `Posts`
   - Category filter: `Videos`
   - Posts count: `4`
   - Order by: `Date`
   - Order: `DESC`
2. Layout:
   - Columns (Desktop): `4`
   - Columns (Tablet): `2`
   - Columns (Mobile): `1`
   - Gap: `16px`
3. Card content:
   - Featured image: ON
   - Category label: ON
   - Title: ON
   - Excerpt/meta: short line (or date/read time)
   - Author: optional (ON/OFF based on your chosen style)

## D. Card Styling

Apply these values in widget style panel:

- Card background: `#ffffff`
- Card border: `1px solid #f0d7e1`
- Radius: `12px` to `14px`
- Category color: `#c3134f`
- Title color: `#1f1720`
- Meta color: `#6f6470`
- Image ratio: around `16:10`

Optional interaction:

- Hover image zoom slightly (`1.03`)
- Hover title color to `#c3134f`

## E. Responsive Rules

1. Desktop must show 4 cards in one row.
2. Tablet must switch to 2 columns.
3. Mobile must switch to 1 column with proper spacing.
4. Ensure card title lines do not overlap or clip.

## F. QA Checklist (Must pass)

1. Section heading and watch link are visible.
2. Exactly 4 latest posts from Videos category show.
3. All cards are clickable and route to single post pages.
4. Spacing and alignment look consistent.
5. 4/2/1 responsive behavior works.

## Done Criteria

Proceed to Step 05 only when this section passes desktop, tablet, and mobile checks.
