# mabed design notes

These design notes explain why mabed keeps its block audit report sorted, small and free of runtime dependencies.

Covers block audit for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings, so this case is handled explicitly.
