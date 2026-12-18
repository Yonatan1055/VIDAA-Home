# Work queue

## T01 · Ready — build the first working preview

- [ ] Create a self-contained browser preview with HTML, CSS and JavaScript. No accounts, secrets, network dependencies or pairing required. Follow DESIGN.md.
- [ ] Use a mock device adapter with distinct app launch, HDMI selection and unavailable states. Simulated actions must be obvious. Make PS5 independently selectable without assuming an HDMI number.
- [ ] Test every navigation path with keyboard only, settings and Back focus restoration, offline/retry, and both viewport sizes. Record actual results. Add a repeatable test and a short Mac preview guide.
- [ ] Share a preview for owner review. Continue independent offline work while awaiting feedback.

## T02 · Ready after preview — check compatibility

- [ ] Review upstream candidates and document supported controls, license, revision, Mac requirements, cloud dependencies and fallback behavior. Check the TV firmware family. Do not infer the exact model.
- [ ] Build a local-only adapter interface and mock tests. Prepare Mac setup, start, stop and uninstall instructions with diagnostics that redact identifying data.

## T03 · Hardware verification after preview approval

- [ ] Confirm model and PS5 input locally, use authorized on-screen pairing, and verify the available apps. Keep the PIN and pairing data on the owner's Mac.
- [ ] Test launching each app and switching to PS5 with the physical remote. Record per-action results, including Apple Music availability. Preserve stock settings.
- [ ] Verify recovery, restart behavior, Mac sleep, power-cycle, Home, Back, volume and input handling. Document what requires the helper. Only enable auto-start if requested and reversible.
