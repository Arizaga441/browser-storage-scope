### Synthetic storage observations

Checks: 7; accepted: 7; review: 0.

- fresh-origin: accepted; observed
- marker-written: accepted; observed
- same-tab-reload: accepted; observed
- independent-tab: accepted; observed
- other-origin: accepted; observed
- fresh-context: accepted; observed
- targeted-cleanup: accepted; observed

Observed namespaced fixture-marker presence only; no existing-key enumeration, storageState export or provider-wide isolation guarantee.

Only the generated marker is written and targeted for cleanup. Keys, values, cookies and authentication state are absent from the report.
