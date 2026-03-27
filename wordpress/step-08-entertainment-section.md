# Step 08 - Entertainment Section Grid

Build only the Entertainment section in this step.

## Goal

Create a 3-card Entertainment section with one card each for:

- Bollywood
- Hollywood
- TV

Each card should include:

- Category label
- Featured image
- Post title
- Author/meta line

Responsive behavior:

- Desktop: 3 columns
- Tablet: 2 columns
- Mobile: 1 column

## A. Add Section Container

1. In Home page (Elementor), add a new section below Fashion.
2. Section settings:
   - Content width: Boxed
   - Max width: 1140px
   - Top/Bottom padding: 40px
   - Background: #fff1f7
   - Optional top/bottom border: 1px solid #f0d7e1

## B. Add Heading Row

1. Add inner container with 2 columns.
2. Left: heading widget text Entertainment.
3. Right: link widget text Explore.
4. Style:
   - Heading size: 34px desktop, 28px tablet, 24px mobile
   - Heading color: #1f1720
   - Explore link color: #c3134f
   - Bottom margin: 20px

## C. Build 3-Card Grid (Category Specific)

Because each card represents a specific category, use one of these methods:

Method 1 (recommended for control):

1. Add one inner container with 3 columns.
2. In each column, add one Posts widget.
3. Configure each widget query:
   - Card 1: Category Bollywood, posts count 1
   - Card 2: Category Hollywood, posts count 1
   - Card 3: Category TV, posts count 1
4. Keep consistent style across the three widgets.

Method 2 (single widget fallback):

1. Use one grid widget with category filter including Bollywood, Hollywood, TV.
2. Set post count to 3.
3. Note: this may not guarantee one-per-category in exact order.

## D. Card Style Targets

- Card background: #ffffff
- Card border: 1px solid #f0d7e1
- Border radius: 12px to 14px
- Category label color: #c3134f
- Title color: #1f1720
- Meta color: #6f6470
- Title hover: #c3134f
- Image ratio: 16:10

## E. Responsive Rules

1. Desktop: three cards in one row.
2. Tablet: two cards per row.
3. Mobile: one card per row.
4. Ensure all cards have equal spacing and readable titles.

## F. QA Checklist (Must pass)

1. Section heading and Explore link are visible.
2. Exactly three cards are visible.
3. Categories are represented as Bollywood, Hollywood, TV.
4. All cards are clickable.
5. Layout shifts 3 to 2 to 1 correctly.

## Done Criteria

Proceed to Step 09 only when this section is complete and responsive.
