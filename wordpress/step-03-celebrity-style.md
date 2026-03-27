# Step 03 - Celebrity Style Section (Elementor Free)

Build only the Celebrity Style section in this step.

## Goal

Replicate Pinkvilla-style layout:

- Section title row at top
- Large featured article card on left
- Three smaller stacked article cards on right
- Responsive collapse to one column on mobile

## A. Add New Section on Home Page

1. Open **Pages > Home > Edit with Elementor**.
2. Add one new section/container below header.
3. Set:
   - Content width: `Boxed`
   - Max width: `1140px`
   - Top/Bottom padding: `40px`

## B. Section Heading Row

1. Add an inner container with 2 columns.
2. Left column: heading widget text `Celebrity Style`.
3. Right column: text link widget `View all`.
4. Style:
   - Heading color: `#1f1720`
   - Heading size: `36px` desktop, `30px` tablet, `26px` mobile
   - Link color: `#c3134f`
   - Bottom margin for heading row: `20px`

## C. Main Layout (Featured + Stacked)

1. Add one container with 2 columns.
2. Column widths:
   - Left: `65%`
   - Right: `35%`
3. Column gap: `18px`

## D. Left Column - Featured Article

Recommended widget approach (free):

1. Use **EA Post Grid** (from Essential Addons) or **Posts** widget if available.
2. Query settings:
   - Source: `Posts`
   - Category filter: `Celebrity Style`
   - Posts count: `1`
   - Order by: `Date`
   - Order: `DESC`
3. Card style:
   - Show featured image: ON
   - Show category label: ON
   - Show title: ON
   - Show author: ON
   - Excerpt: OFF or short
4. Image ratio: around `16:10`.
5. Title font size: `30px` desktop, `24px` tablet, `22px` mobile.

## E. Right Column - 3 Stacked Small Posts

1. Add another **EA Post Grid** (or equivalent).
2. Query settings:
   - Source: `Posts`
   - Category filter: `Celebrity Style`
   - Posts count: `3`
   - Offset: `1` (to skip featured article)
   - Order by: `Date`
   - Order: `DESC`
3. Layout settings:
   - 1 column
   - Vertical card stack
4. Each small card style:
   - Smaller image thumbnail
   - Category label ON
   - Title ON
   - Author ON
   - Compact spacing

## F. Responsive Settings

1. Tablet:
   - Keep 2-column layout if space allows (`60/40` optional).
2. Mobile:
   - Change to 1 column.
   - Featured card appears first.
   - Three smaller cards follow.

## G. Styling Targets

- Section background: `transparent` or `#fff9fc`
- Card background: `#ffffff`
- Card border: `1px solid #f0d7e1`
- Category label color: `#c3134f`
- Title color: `#1f1720`
- Meta/author color: `#6f6470`
- Card radius: `12px` to `14px`

## H. QA Checklist (Must pass)

1. Featured post is visibly larger than side posts.
2. Exactly 3 stacked small posts on right.
3. Category label, title, and author are visible.
4. All cards are clickable.
5. Mobile view becomes single-column and readable.

## Done Criteria

Proceed to Step 04 only when this section matches the target layout and passes mobile checks.
