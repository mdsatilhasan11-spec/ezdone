# Goal Description
Refine the EzDone Finance App to be properly mobile-first, optimizing for standard phone widths (360px - 390px). The focus is on reducing excessive vertical spacing, tightening UI components (like field heights and card paddings), and ensuring a clean, polished, one-handed mobile experience without altering existing features.

## Proposed Changes

### Styles (styles.css)
Reduce and refine CSS to tighten up the layout and spacing across the board:
- **Global & Spacing**: 
  - Change `.mt-4` to be smaller (e.g. `1.25rem` instead of `1.5rem`).
  - Change `.mt-3` to `0.85rem` or `0.75rem`.
- **Containers**:
  - Reduce `.panel, .reminder-card` padding from `1.5rem` to `1rem` for small screens, and adjust `margin-bottom` to `1rem`.
  - Reduce `.page-shell` padding to `0.5rem 0.75rem 4.5rem`, ensuring tighter sides on phones.
- **Forms & Inputs**:
  - Reduce `gap: 1.25rem` in forms (`.expense-form, .loan-form`, `.stack`) to `1rem` or `0.85rem`.
  - Adjust `.stacked-field input:not([type="radio"]), .stacked-field select` padding from `0.85rem 1rem` to `0.65rem 0.85rem` to reduce vertical height.
  - Adjust segmented control padding `.segment` from `0.65rem 1rem` to `0.5rem 0.75rem`.
- **Buttons**:
  - Adjust `.primary-button, .ghost-button` padding from `0.85rem 1.5rem` to `0.75rem 1.25rem`.
  - Make Export buttons less visually dominant by ensuring they use `.text-button` or a smaller, tighter ghost styling across Monthly, Loans, and Earnings.
  - Update reminder actions layout to be more compact.
- **Header**:
  - Reduce `.app-header` padding from `1.5rem 1rem 0.5rem` to `1rem 1rem 0.25rem` to save vertical space.
  - Adjust `.app-title` font size slightly if necessary.
- **Home Summary**:
  - Reduce `.metric` padding from `1.25rem` to `0.85rem 1rem` to save space while keeping totals clear.
- **Day Chips & Lists**:
  - Adjust `.day-chip span` size to `32px` instead of `36px`.
  - Tweak `.clean-list-item`, `.list-card`, and list actions to be readable but slightly more compact.
  - Reduce standard icon size on edit/delete from `18px` to `16px` using scale or SVG width/height override to lower visual dominance.
- **Bottom Nav**:
  - Ensure labels and icons are sized perfectly for small screens. Keep height around `54px` total minimal.

### HTML (index.html)
- Change "Export CSV" buttons on Loans and Earnings pages to use class `text-button` instead of `ghost-button` to match the Monthly page and reduce dominance.
- Simplify button labels in Reminder section if needed (e.g. they are already small: "Save", "Notify", "Test").

## Verification Plan
### Automated Tests
- Serve the application using a local server (e.g. `python3 -m http.server 8000`).
- Open the application using a browser agent.
- Capture screenshots of Home, Monthly, Loans, and Earnings pages in a simulated mobile viewport (e.g., width=375, height=812) to visually confirm the spacing, text cut-offs, and touch targets are correct and don't overflow.

### Manual Verification
- The user can open the refined `index.html` on their end or via the live output to visually inspect the mobile refinements, verifying padding, element heights, and overall tightness.
