# CSS Grid Project Accessibility Review

## Structure and reading order
- [ ] Keep DOM order logical even when visual placement changes with CSS Grid.
- [ ] Use semantic elements for page sections and repeated content.
- [ ] Avoid positive tabindex values to force a visual navigation order.

## Responsive grid behavior
- [ ] Use flexible tracks such as fractional units and minmax() where appropriate.
- [ ] Check that long text and images do not force grid items beyond their tracks.
- [ ] Verify the layout at phone, tablet, and desktop widths.

## Accessibility checks
- [ ] Confirm keyboard focus follows a meaningful order.
- [ ] Check contrast and visible focus indicators.
- [ ] Test at 200% zoom and confirm no important content is hidden.
