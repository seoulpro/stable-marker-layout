## Summary

<!-- Describe the layout problem or maintenance change. -->

## Layout contract

<!--
Call out changes to determinism, collision handling, density, anchors,
obstacle precedence, previous-state reuse, or public types. Write "none" if
the observable contract is unchanged.
-->

## Verification

- [ ] `npm run check`
- [ ] Regression tests cover relevant box, cell, pressure, or reset boundaries
- [ ] Fixtures use only synthetic coordinates and identifiers
- [ ] Performance-sensitive changes include `npm run benchmark` results
- [ ] Public behavior is reflected in the README and changelog
