# Roblox implementation checklist

Use during code review. This checklist does not replace current Creator Hub documentation.

## UI
- [ ] Uses supported native fonts or uploaded approved artwork.
- [ ] Primary controls have readable labels and states.
- [ ] Responsive constraints/layouts are used instead of fixed desktop-only positions.
- [ ] Safe areas and Roblox top bar are respected.
- [ ] Touch hit areas are comfortable.
- [ ] Keyboard/controller focus path exists for main actions.
- [ ] Preferred input changes update hints/controls.
- [ ] Device Emulator checked at target aspect ratios.

## Remotes and interactions
- [ ] Every client->server request has a documented payload schema.
- [ ] Server validates type, size, range, permission, current state, and distance.
- [ ] Rate limiting is applied to high-impact requests.
- [ ] Client cannot grant rewards, finish objectives, or set authoritative object transforms.
- [ ] `Touched` and ProximityPrompt signals are not treated as proof without validation.
- [ ] Duplicate requests cannot duplicate rewards or transitions.

## Physics
- [ ] Critical assemblies have a documented network ownership strategy.
- [ ] Multi-client behavior tested in Studio.
- [ ] Force, velocity, and angular movement are bounded.
- [ ] Disconnect, reset, mission-end, and out-of-bounds cleanup exist.
- [ ] Recovery path tested.

## Data
- [ ] Schema version exists.
- [ ] Data calls are protected and bounded.
- [ ] Retry logic only retries transient failures and is bounded.
- [ ] Concurrent update behavior is safe.
- [ ] No per-frame or noisy writes.
- [ ] Test data is separated from production data.
