# Step 05 - Movie Reviews Section (Elementor Free)

Build only the Movie Reviews section in this step.

## Goal

Create a review-focused grid with:

- Section heading: `Movie Reviews`
- 3 review cards on desktop
- Each card shows image, category label, rating, title, and short snippet/author
- Responsive behavior:
  - Desktop: 3 columns
  - Tablet: 2 columns
  - Mobile: 1 column

## A. Add Section Container

1. In **Home page (Elementor)**, add new section below Exclusive Videos.
2. Section settings:
   - Content width: `Boxed`
   - Max width: `1140px`
   - Top/Bottom padding: `40px`
   - Background: `#ffffff`

## B. Add Heading Row

1. Add inner container with 2 columns.
2. Left: heading widget `Movie Reviews`.
3. Right: link widget `Read reviews`.
4. Styling:
   - Heading color: `#1f1720`
   - Heading size: `34px` desktop, `28px` tablet, `24px` mobile
   - Right link color: `#c3134f`
   - Margin bottom: `20px`

## C. Add Reviews Grid

Use **EA Post Grid** (or Elementor Posts widget equivalent).

1. Query settings:
   - Source: `Posts`
   - Category: `Movie Reviews`
   - Posts count: `3`
   - Order by: `Date`
   - Order: `DESC`
2. Layout:
   - Desktop columns: `3`
   - Tablet columns: `2`
   - Mobile columns: `1`
   - Gap: `16px`
3. Content visibility:
   - Featured image: ON
   - Category: ON
   - Title: ON
   - Excerpt: ON (short, 12-18 words)
   - Author: ON (or date if author hidden)

## D. Add Rating Badge (Free Method)

Elementor free post widgets usually do not provide custom rating fields by default.
Use one of the following free methods:

Method 1 (fastest):
1. Include rating text at start of excerpt, e.g. `4.0/5 - A gripping drama with...`
2. Style excerpt so rating appears prominent.

Method 2 (better control):
1. Install free custom field plugin: **Advanced Custom Fields**.
2. Create custom field `rating` for posts.
3. If your grid widget supports dynamic fields, map rating field near title/meta.

Recommended display format:
- `4.0/5`
- `3.5/5`
- `4.5/5`

## E. Card Styling Targets

- Card background: `#ffffff`
- Border: `1px solid #f0d7e1`
- Radius: `12px` to `14px`
- Category label: `#c3134f`
- Title color: `#1f1720`
- Meta/snippet color: `#6f6470`
- Rating pill background: `#1f1720`
- Rating text: `#ffffff`

## F. Responsive Rules

1. Desktop: 3 cards in one row.
2. Tablet: 2 cards per row.
3. Mobile: single-column stack.
4. Ensure title + snippet lengths stay readable and aligned.

## G. QA Checklist (Must pass)

1. Three review posts are displayed.
2. Every review card shows a visible rating value.
3. Each card is clickable to single post page.
4. Grid properly shifts to 2 and 1 columns on smaller screens.
5. Typography and spacing match previous sections.

## Done Criteria

Proceed to Step 06 only when rating display is visible and responsive layout is stable.
