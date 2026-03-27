# Step 09 - Health and Beauty Section Grid

Build only the Health and Beauty section in this step.

## Goal

Create a section with:

- Heading row: Health & Beauty + Explore
- 3 article cards in a clean editorial grid
- Category mix from Health and Beauty posts
- Responsive behavior:
  - Desktop: 3 columns
  - Tablet: 2 columns
  - Mobile: 1 column

Each card must include:

- Category label
- Featured image
- Post title
- Author/meta line

## A. Add Section Container

1. In Home page (Elementor), add a new section below Entertainment section.
2. Section settings:
   - Content width: Boxed
   - Max width: 1140px
   - Top/Bottom padding: 40px
   - Background: #ffffff

## B. Add Heading Row

1. Add inner container with 2 columns.
2. Left: Heading widget text Health & Beauty.
3. Right: Link widget text Explore.
4. Style:
   - Heading size: 34px desktop, 28px tablet, 24px mobile
   - Heading color: #1f1720
   - Link color: #c3134f
   - Bottom margin: 20px

## C. Add Posts Grid

Use EA Post Grid or Elementor Posts widget.

1. Query settings:
   - Source: Posts
   - Include categories: Health, Beauty
   - Posts count: 3
   - Order by: Date
   - Order: DESC
2. Layout settings:
   - Desktop columns: 3
   - Tablet columns: 2
   - Mobile columns: 1
   - Gap: 16px
3. Card content visibility:
   - Featured image: ON
   - Category label: ON
   - Title: ON
   - Author/meta: ON
   - Excerpt: optional short text

## D. Card Style Targets

- Card background: #ffffff
- Border: 1px solid #f0d7e1
- Radius: 12px to 14px
- Category label: #c3134f
- Title color: #1f1720
- Meta color: #6f6470
- Title hover color: #c3134f
- Image ratio: 16:10

## E. Responsive Rules

1. Desktop: 3 cards in one row.
2. Tablet: 2 cards per row.
3. Mobile: single-column stack.
4. Maintain consistent spacing with previous sections.

## F. QA Checklist (Must pass)

1. Section heading and Explore link are visible.
2. Exactly 3 posts are visible from Health/Beauty categories.
3. Every card is clickable.
4. Category labels show correctly.
5. 3 to 2 to 1 layout behavior works.

## Done Criteria

Proceed to Step 10 only when this section is complete and fully responsive.
