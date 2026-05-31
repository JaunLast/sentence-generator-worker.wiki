# Visual Regression Testing Checklist - Storybook

## Test Date: _________
## Tester: _________

---

## BaseButton Component (`Components/BaseButton`)

### ✅ Variants
- [ ] **Primary** - Blue background, white text, sparkle icon, pill-shaped, shadow
- [ ] **Secondary** - Dark slate background, light text, border, pill-shaped
- [ ] **Ghost** - Transparent background, light text, pill-shaped

### ✅ Sizes
- [ ] **Small** - Smaller padding and text
- [ ] **Medium** - Default size
- [ ] **Large** - Larger padding and text with sparkle icon

### ✅ States
- [ ] **Primary** - Normal state with hover effect
- [ ] **PrimaryLoading** - Shows spinner and "Loading..." text
- [ ] **PrimaryDisabled** - Reduced opacity, no hover, cursor not-allowed

### ✅ Icon Variations
- [ ] **WithIcon** - Sparkle icon appears before text
- [ ] **WithoutIcon** - No icon, just text

### Visual Checks
- [ ] Border radius is fully rounded (pill-shaped)
- [ ] Sparkle icon renders correctly (two stars)
- [ ] Hover states work (background darkens, shadow increases)
- [ ] Loading spinner animates smoothly
- [ ] Disabled state shows reduced opacity
- [ ] Text is centered and properly aligned
- [ ] Spacing between icon and text is consistent

---

## WordDropdown Component (`Components/WordDropdown`)

### ✅ Part of Speech Variations
- [ ] **NounDefault** - Empty selection, shows placeholder
- [ ] **NounSelected** - "Architecture" selected
- [ ] **VerbDefault** - Empty selection
- [ ] **VerbSelected** - "Illuminates" selected
- [ ] **AdjectiveDefault** - Empty selection
- [ ] **AdjectiveSelected** - "Ethereal" selected
- [ ] **AdverbDefault** - Empty selection
- [ ] **AdverbSelected** - "Efficiently" selected

### ✅ States
- [ ] **Loading** - Shows "Loading..." in dropdown button, disabled state
- [ ] **Error** - Shows error message below, "Error loading words" in button
- [ ] **EmptyWordList** - Shows "No words available" when dropdown opens
- [ ] **WithoutCustomInput** - Custom input field is hidden

### ✅ Interactive Features
- [ ] **Dropdown Toggle** - Click button to open/close dropdown
- [ ] **Word Selection** - Click word in dropdown to select it
- [ ] **Custom Input** - Type in custom input field and submit
- [ ] **Click Outside** - Dropdown closes when clicking outside
- [ ] **Chevron Animation** - Chevron rotates 180° when dropdown opens

### ✅ All Four Dropdowns
- [ ] **AllFourDropdowns** - Grid layout with all 4 dropdowns (NOUN, VERB, ADJECTIVE, ADVERB)
- [ ] All dropdowns function independently
- [ ] Grid spacing is consistent

### Visual Checks
- [ ] Card background is very dark gray (#1a1a1a)
- [ ] Borders are dark and subtle (#444748)
- [ ] Dropdown button background is pure black (#000000)
- [ ] Input field background is pure black (#000000)
- [ ] Label text is white and uppercase
- [ ] Selected word text is large (text-xl) and white
- [ ] Placeholder text is gray
- [ ] Custom input placeholder is visible
- [ ] Dropdown menu appears below button with proper z-index
- [ ] Dropdown items have hover effect (opacity change)
- [ ] Error text is red and visible
- [ ] All rounded corners are consistent (rounded-2xl for card, rounded-lg for inputs)
- [ ] Padding and spacing match design
- [ ] Hover states work on dropdown button (border lightens)

---

## Cross-Component Testing

### ✅ Dark Theme Consistency
- [ ] Both components work well on dark background
- [ ] Colors are consistent across components
- [ ] Text is readable on all backgrounds

### ✅ Responsive Behavior
- [ ] Components maintain layout at different viewport sizes
- [ ] Text doesn't overflow containers
- [ ] Buttons and dropdowns are appropriately sized

---

## Issues Found

| Component | Story | Issue Description | Severity | Status |
|-----------|-------|-------------------|----------|--------|
|           |       |                   |          |        |
|           |       |                   |          |        |
|           |       |                   |          |        |

---

## Notes

_Add any additional observations or recommendations here:_

---

## Sign-off

- [ ] All visual checks passed
- [ ] All interactive features work as expected
- [ ] Components match design specifications
- [ ] Ready for integration into main app

**Approved by:** _________________ **Date:** _________
