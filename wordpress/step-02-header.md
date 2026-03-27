# Step 02 - Header Build (Elementor Free + ElementsKit Lite)

Build only the header in this step.

## Goal

- Logo on left
- Navigation on right (Latest, Videos, Entertainment, Lifestyle, Korean, Fashion, Health, Beauty)
- Sticky header on scroll
- Hamburger menu on mobile

## A. Create Header Template

1. Go to **ElementsKit > Header Footer**.
2. Click **Add New**.
3. Name: `Main Header`.
4. Type: `Header`.
5. Conditions: `Entire Site`.
6. Status: `Active`.
7. Click **Edit with Elementor**.

## B. Header Structure in Elementor

1. Add one section/container with 2 columns.
2. Set content width to `Boxed` and width around `1140px`.
3. Set vertical align to `Middle`.
4. Set min height to `74px`.
5. Left column width: `25%`.
6. Right column width: `75%`.

## C. Left Column - Logo

1. Add **Site Logo** widget (or Image widget if site logo is not set).
2. Use placeholder logo if needed.
3. Max width: `140px` to `170px`.
4. Link to homepage.

## D. Right Column - Navigation

1. Add **ElementsKit Nav Menu** widget.
2. Select menu: `Main Menu`.
3. Alignment desktop: `Right`.
4. Menu item gap: around `18px`.
5. Typography:
   - Size: `14px` to `15px`
   - Weight: `600`
6. Normal text color: `#2b1d2b`.
7. Hover/Active color: `#e91e63`.

## E. Sticky Header Settings

If available in ElementsKit header settings:

1. Enable **Sticky Header**.
2. Sticky on: `Desktop + Tablet + Mobile`.
3. Sticky background: `#fff9fc` (or white).
4. Add bottom border: `1px solid #f0d7e1`.
5. Optional shadow: subtle (`0 6px 20px rgba(216,27,96,0.08)`).

If your setup does not show sticky options:

1. Install free plugin: **Sticky Header Effects for Elementor**.
2. Enable sticky for the header section from its Advanced options.

## F. Mobile Hamburger Menu

1. In Nav Menu widget, set breakpoint at `Tablet` or `Mobile` (recommended: `Tablet`).
2. Enable hamburger/toggle icon.
3. Toggle icon color: `#2b1d2b`.
4. Mobile dropdown background: `#fff8fc`.
5. Menu item padding: about `12px` vertical.
6. Divider between items: `1px solid #f4dfeb`.

## G. Header Style Values (Recommended)

- Header background: `#fff9fc`
- Border bottom: `#f0d7e1`
- Menu normal: `#2b1d2b`
- Menu hover: `#c3134f`
- Accent: `#e91e63`

## H. Test Checklist (Must pass)

1. On desktop, logo left and menu right.
2. On scroll, header stays visible.
3. On mobile, hamburger appears.
4. Hamburger opens and closes properly.
5. Clicking any menu item closes the mobile dropdown.

## Done Criteria

Proceed to Step 03 only when all checks above pass.
