### TL;DR

- Storage-scope tests should use fresh contexts and explicit nonsecret markers rather than inspecting existing browser data.
- This project observes localStorage and sessionStorage marker matches across reloads, independent tabs, controlled origins, and contexts.
- The original Chromium demo produces seven accepted observations and performs targeted marker cleanup.
- Reports contain booleans and review states; they omit generated marker names, stored values, cookies, and authentication exports.

## Observe a marker instead of exporting a browser profile

A storage boundary experiment asks whether one known synthetic value is visible from a specific browsing context. The experiment does not need a dump of the context's other keys, cookies, or authentication state.

The repository creates fresh contexts, writes a generated namespaced marker with an explicitly fictional value, records expected and observed matches, then targets that marker for cleanup. Its pipeline is `approved fixture pages → synthetic setup → scope observations → cleanup → matrix`.

The [Web Storage specification](https://html.spec.whatwg.org/multipage/webstorage.html) defines local and session storage as distinct mechanisms. This small laboratory records selected behavior in the tested browser. It is not a provider isolation certification, a secure-deletion claim, or a tool for finding existing secrets.

## Choose two explicit origins and independent tabs

The configuration supplies two approved fixture URLs on different origins. Credentials, queries, and fragments are rejected. Both pages must be suitable for this controlled experiment, since the workflow writes its own nonsecret marker into a fresh context.

The [example configuration](config.example.json) uses clearly fictional public hostnames. Replace them only with authorized reachable fixture pages for a hosted run. Two paths on one origin do not meet the two-origin requirement; origin comparison includes scheme, hostname, and port.

The independent same-origin tab is created through the context's new-page operation, not by opening a child from the first page. That distinction is deliberate. The [sessionStorage reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage) explains that an opener-created page may initially receive a copy of session storage. The default experiment avoids that additional variable.

## Prepare the local browser laboratory

The example requires Node.js 22.12 or newer. Its lockfile pins `playwright-core` to 1.62.1:

```bash
npm ci
```

The verified run used a cached Chromium executable. You can point `PLAYWRIGHT_CHROMIUM_EXECUTABLE` at another approved installation. **Fresh-install gap:** downloading a new browser was not executed for this article; the optional command is:

```bash
npx --no-install playwright-core install chromium
```

All local fixtures and loopback authentication tests run without a real provider key. Optional hosted execution needs account access, a valid Nstdata key, and two authorized remotely reachable fixtures. Authenticated service CDP was not run. The demonstrated context behavior is local Chromium evidence.

## Follow the seven observations

The local command launches two small fixture servers, making their different ports distinct controlled origins:

```bash
npm run demo
```

The first observation checks that the generated marker does not match in either storage mechanism. The workflow then writes the synthetic value and confirms both matches in the first tab. A reload keeps that same tab and tests the marker again.

Next, a deliberately independent tab visits the first origin. Its local marker should match while its session marker should not. A page on the second origin should match neither marker. A fresh browser context visiting the original origin should also match neither marker.

The final observation follows targeted cleanup in the original page and expects both matches to be absent. The [committed report](example-output/report.md) presents the actual seven accepted checks; the [JSON matrix](example-output/report.json) preserves each expectation and observation.

These results belong to the original fixture run. A new browser configuration, storage restriction, origin arrangement, or application script is a new experiment. Preserve review outcomes instead of replacing them with the fixture's expected answers.

## Preserve unknown access separately from a false match

The observer returns either `observed` with two booleans or `storage_unavailable` with unknown values. A blocked getter is therefore not silently presented as a missing marker.

The marker-writing step also checks that its generated key is unused before writing. A failed setup produces a review result with an explicit setup row. The tool stops the scope experiment rather than claiming that it learned a boundary from data it never established.

The [localStorage reference](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) documents origin-scoped storage behavior and possible access restrictions. The fixture test suite includes an original page that deliberately denies access, allowing the unknown path to be executed without depending on a browser's privacy settings.

Each recorded check names a role such as `independent-tab` or `other-origin`. The report does not retain the random key, marker value, existing-key names, or a storage-state export. It also does not describe a false marker match as proof that an origin stores no other data.

## Clean up only the synthetic state

Cleanup targets the generated namespaced key and removes a value only when it matches the known fixture marker. It never calls `clear`, enumerates the origin's keys, or exports cookies. Fresh contexts and pages are closed after the experiment, including failure paths.

The normal report contains `cleanup_requested` and `cleanup_confirmed`. A blocked setup may leave cleanup unconfirmed, and the owned context is still closed. Neither a closed tab nor a report field establishes secure erasure from a browser profile or operating system.

One regression test adds an unrelated original fixture value, performs marker setup and cleanup, and checks that the unrelated value survives. Another rejects attempts to use arbitrary non-namespaced keys through the helper. These checks establish the local implementation's targeted operations, not a general data-loss guarantee for arbitrary websites.

## Reproduce the scope matrix with meaningful tests

The tests run real Chromium for local sharing, session separation, reload persistence, blocked access, and targeted cleanup. Additional real loopback HTTP cases verify the cloud adapter's key headers, temporary credentials, single creation, bounded polling, and stop confirmation with fictional credentials.

```bash
node run.mjs demo --out runs/repeat
npm test
```

Use a new output path for each run. Existing directories are rejected so an earlier scope matrix remains available for comparison. The report includes JSON, a readable Markdown summary, and a CSV matrix for further inspection.

A CSV cell marked `unknown` requires the JSON status to understand its cause. An accepted matrix means the explicit marker checks matched in that run; it does not prove that an entire application has correct storage behavior or that a cloud service provides a particular isolation guarantee.

## Connect an approved managed browser environment

Nstdata Cloud Browser supplies managed Chromium access through its [temporary CDP connection workflow](https://docs.nstdata.io/docs/cloud-browser/browser-automation/overview?utm_source=github-post&utm_content=browser-storage-scope). The repository creates the fresh contexts and implements its own marker policy and report. No native storage-audit capability is assumed.

Create a private `.env` from `.env.example` and a `config.json` from the example configuration. Use the intended personal or eligible team scope consistently. Keep keys and temporary connection credentials outside GitHub.

**Authenticated-provider gap:** the next command requires your own valid key and has not been run through the hosted service. Both configured fixture URLs must be authorized and accessible from that browser.

```bash
node --env-file=.env run.mjs cloud --config config.json --out runs/cloud
```

The command requests stop for the managed session it creates and polls until termination is confirmed. Inspect `lifecycle.json` when that confirmation fails. Browser-client disconnection is a separate event from ending the service session.

## FAQ

**Q: Does the tool read existing storage keys?**

No. It accesses only its generated namespaced marker and does not enumerate the origin's other keys. Tests use explicit unrelated fixture data only to check cleanup behavior.

**Q: Why use an independent tab instead of a popup?**

An opener-created page can copy initial session storage. The default experiment deliberately creates independent tabs so that behavior is not confused with the selected session-storage boundary.

**Q: Does an absent marker prove the origin has no data?**

No. The observer only reports whether the selected synthetic value matches. It makes no statement about other keys or browser state.

**Q: What happens if storage access is blocked?**

The report preserves an unavailable state and unknown marker observations. Setup failure prevents the later boundary checks from being presented as successful evidence.

**Q: Can the original matrix run without Nstdata credentials?**

Yes. Its local servers, Chromium checks, and fictional HTTP contract tests run independently of a provider account. Hosted mode has separate prerequisites.

**Q: Does a passing matrix certify cloud-session isolation?**

No. A passing matrix describes these fresh contexts, origins, and markers in one observed run. It cannot establish provider-wide security or retention properties.
