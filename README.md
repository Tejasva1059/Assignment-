# Pinkvilla Homepage Assignment - Starter Build

This workspace now includes a front-end starter that mirrors the required homepage sections.

## File Structure

- `index.html` - Homepage layout scaffold
- `assets/css/styles.css` - Theme styles, section spacing, grids, responsive rules
- `assets/js/main.js` - Mobile hamburger menu toggle logic
- `assets/images/` - Local images can be stored here

## Step-by-Step Build Plan

### Step 1: Foundation

1. Open `index.html` in browser and verify the page loads.
2. Confirm sticky header and mobile menu are working.
3. Confirm all links are clickable placeholders.

### Step 2: Header

1. Replace placeholder logo text with your logo image.
2. Keep nav items in the same order:
   - Latest, Videos, Entertainment, Lifestyle, Korean, Fashion, Health, Beauty
3. Keep sticky behavior enabled.

### Step 3: Main Content Blocks

1. Celebrity Style:
   - Featured post on left, stacked compact cards on right.
2. Exclusive Videos:
   - 4-card desktop grid.
3. Movie Reviews:
   - 3 cards with rating badges.
4. Entertainment Spotlight:
   - Distinct category blocks for Bollywood, Hollywood, TV, South.

### Step 4: Category Sections

1. Fashion 3-card grid.
2. Entertainment 3-card grid.
3. Health & Beauty 3-card grid.

### Step 5: Footer

1. Add Privacy Policy, About Us, Contact links.
2. Keep social icons visible and aligned.

### Step 6: Responsive QA

1. Desktop: full multi-column layout.
2. Tablet: two-column where applicable.
3. Mobile: all grids collapse to one column.
4. Mobile menu should open/close cleanly.

## WordPress + Elementor Mapping

Use this starter as a visual reference while building in WordPress:

1. Install `Hello Elementor` theme.
2. Install plugins:
   - Elementor (free)
   - ElementsKit Lite (header/footer + menu)
   - Essential Addons for Elementor (post grids)
3. Create a static home page and edit with Elementor.
4. Build sections in this order:
   - Header
   - Celebrity Style
   - Exclusive Videos
   - Movie Reviews
   - Entertainment split
   - Fashion
   - Entertainment
   - Health & Beauty
   - Footer

## Next Work Item

Replace placeholder images (`picsum`) with real media and connect article cards to real WordPress posts.
