# Step 06 - Entertainment Spotlight (Bollywood, Hollywood, TV, South)

Build only the Entertainment Spotlight section in this step.

## Goal

Create a category-split entertainment section with 4 distinct blocks:

- Bollywood
- Hollywood
- TV
- South

Each block should have:

- Category title
- 2 compact clickable article links
- Distinct visual accent color per category

## A. Add Section Container

1. In **Home page (Elementor)**, add a new section below Movie Reviews.
2. Section settings:
   - Content width: `Boxed`
   - Max width: `1140px`
   - Top/Bottom padding: `40px`
   - Background: `#fff1f7`
   - Top/Bottom border: `1px solid #f0d7e1`

## B. Section Heading Row

1. Add inner container with 2 columns.
2. Left: heading `Entertainment Spotlight`.
3. Right: link `See more`.
4. Style:
   - Heading color: `#1f1720`
   - Heading size: `34px` desktop, `28px` tablet, `24px` mobile
   - Link color: `#c3134f`
   - Bottom margin: `20px`

## C. 4-Block Layout

1. Add one container with 4 columns.
2. Desktop: 4 columns.
3. Tablet: 2 columns.
4. Mobile: 1 column.
5. Gap: `14px` to `16px`.

## D. Build One Category Block (then duplicate)

For each column:

1. Add inner box/container.
2. Add heading widget with category name.
3. Add a posts list widget (or Post Grid with compact options) filtered by that category.
4. Show exactly 2 latest posts in compact text-link style.

If using a generic Posts widget:

- Query by single category.
- Post count: `2`.
- Hide large image or set tiny thumbnail.
- Show title only (or title + very short meta).

## E. Category Filters and Colors

Use these exact category mappings:

- Bollywood: category `Bollywood`
- Hollywood: category `Hollywood`
- TV: category `TV`
- South: category `South`

Use distinct accent top borders:

- Bollywood: `#d81b60`
- Hollywood: `#f57c00`
- TV: `#00897b`
- South: `#5e35b1`

## F. Block Styling Targets

- Block background: `#ffffff`
- Block border: `1px solid #f0d7e1`
- Top accent border: `4px solid` (category color)
- Border radius: `12px`
- Heading size: `22px`
- Link text color: `#2f2232`
- Link hover: `#c3134f`

Article link separators:

- Use thin dashed divider: `1px dashed #ebd8e1`

## G. Responsive Rules

1. Desktop: 4 blocks in one row.
2. Tablet: 2x2 layout.
3. Mobile: 1 block per row.
4. Preserve spacing and readability in all breakpoints.

## H. QA Checklist (Must pass)

1. Four distinct category blocks are visible.
2. Each block has correct category heading and latest 2 posts.
3. Accent colors match category styles.
4. All titles are clickable.
5. Layout shifts 4 -> 2 -> 1 properly by device.

## Done Criteria

Proceed to Step 07 only when all four category blocks render correctly and pass responsive checks.
