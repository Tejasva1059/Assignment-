# Step 07 - Fashion Section Grid

Build only the Fashion section in this step.

## Goal

Create a Fashion category section with:

- Heading row: `Fashion` + `Explore`
- 3 article cards in desktop grid
- Responsive behavior:
  - Desktop: 3 columns
  - Tablet: 2 columns
  - Mobile: 1 column
- Each card must show:
  - Category label
  - Featured image
  - Post title
  - Author/meta line

## A. Add Section Container

1. In **Home page (Elementor)**, add a new section below Entertainment Spotlight.
2. Section settings:
   - Content width: `Boxed`
   - Max width: `1140px`
   - Top/Bottom padding: `40px`
   - Background: `#ffffff`

## B. Add Heading Row

1. Add inner container with 2 columns.
2. Left: heading widget `Fashion`.
3. Right: link widget `Explore`.
4. Style:
   - Heading size: `34px` desktop, `28px` tablet, `24px` mobile
   - Heading color: `#1f1720`
   - Link color: `#c3134f`
   - Margin bottom: `20px`

## C. Add Fashion Posts Grid

Use **EA Post Grid** (or Elementor Posts widget equivalent).

1. Query settings:
   - Source: `Posts`
   - Category: `Fashion`
   - Posts count: `3`
   - Order by: `Date`
   - Order: `DESC`
2. Layout settings:
   - Desktop columns: `3`
   - Tablet columns: `2`
   - Mobile columns: `1`
   - Gap: `16px`
3. Card content visibility:
   - Featured image: ON
   - Category label: ON
   - Title: ON
   - Author/meta: ON
   - Excerpt: optional short text

## D. Card Styling Targets

- Card background: `#ffffff`
- Border: `1px solid #f0d7e1`
- Border radius: `12px` to `14px`
- Category label color: `#c3134f`
- Title color: `#1f1720`
- Meta/author color: `#6f6470`
- Hover title color: `#c3134f`
- Image ratio: `16:10`

## E. Responsive Rules

1. Desktop: exactly 3 cards in one row.
2. Tablet: 2 cards in row.
3. Mobile: single-card stack.
4. Ensure text remains readable and card heights remain balanced.

## F. QA Checklist (Must pass)

1. Heading and Explore link visible.
2. Exactly 3 latest Fashion posts shown.
3. All cards are clickable.
4. Category label, title, and author/meta are visible on every card.
5. 3/2/1 layout works on desktop/tablet/mobile.

## Done Criteria

Proceed to Step 08 only when Fashion section is complete and responsive.
