# Mondrian Grid QA Checklist

Date: 2026-12-12

## Grid composition
- [ ] Confirm all colored and neutral blocks occupy the intended grid areas.
- [ ] Check row and column tracks add up to the intended composition size.
- [ ] Verify gaps remain consistent between grid items.
- [ ] Remove or clearly label obsolete commented-out layout experiments.

## Responsive and maintainability checks
- [ ] Test a smaller-screen layout without horizontal scrolling.
- [ ] Keep class names consistent and avoid accidental multi-class typos.
- [ ] Use CSS custom properties for repeated palette values where helpful.
- [ ] Check that the composition remains centered at common viewport sizes.

## Future enhancements
- [ ] Add a compact responsive grid or scale the composition proportionally.
- [ ] Document the intended grid dimensions.
- [ ] Keep decorative elements hidden from assistive technology when appropriate.