# ponul design notes

These design notes explain why ponul keeps its ring map report sorted, small and free of runtime dependencies.

Covers ring map for geographic coordinates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- WGS84 and web mercator coordinates look alike but are not interchangeable, so this case is handled explicitly.
