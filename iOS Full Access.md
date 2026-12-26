# iOS Full Access — Tim's fork

Name: iOS Full Access (Tim's name, 2026-12-25; based on Poki). Separate project, NOT Rootkit.
Owner direction (2026-12-25): fork one and make it mine — Skydive-style iPhone control for Womp / Tim's other AIs, like his own app. No paid: free/local only.

## Attribution and license
- Upstream: JosssphZhou/poki, commit 03b49d4 (2026-12-25 clone).
- Code: AGPL-3.0-only. Keep copyright/license notices. If a modified version is published or offered over a network, AGPL source obligations apply.
- Brand: Poki name, bear, and icon are NOT covered by the AGPL (see BRAND.md). Private personal build may keep them unchanged. Before publishing a changed build: replace bear/icon/artwork, rename app, use Tim's own bundle identifiers, and say truthfully "based on Poki".

## What makes this Tim's app (build order)
1. Agent picker/router: Womp (default), Hackbot, Gemini, Grok, Devin, Aura, Local Ollama. One driver at a time, visible lock, handoff log.
2. Brain routes, no paid: ChatGPT Plus sign-in already in Poki, custom OpenAI-compatible endpoint (LiteLLM/Ollama on Tim's PC over Tailscale), free-tier keys only if Tim approves. Subscriptions are not API keys — verify each route live, label Direct/Relay/Copy/Registered/Wired honestly, never fake-live.
3. Safety gates: approval before send/post/delete/pay/settings/credential changes; kill switch; per-action log with before/after screenshot; stop before sensitive apps; Tim enters passwords/passcodes himself.
4. Agent CMD Center integration: Phone screen (own tab/screen, neat/structured, not busy), task queue, skills/presets, customize per area. Global for all projects/agents, not ROOTKIT-only.
5. Rebrand: own name/icon/artwork/bundle ID, remove Poki bear assets, keep notices.
6. Proof test: screenshot + UI tree, one Calculator tap (47 x 29 = 1363, then +10 = 1373), verify, stop. Then Notes, then a real app task with approval gate.

## Install path (to verify live)
- Windows PC + USB + free Apple Account via Poki Setup; iOS 18+; Developer Mode + Automation Mode; LocalDevVPN-style 10.7.0.1 routing; free signing renews every 7 days.
- Tim-only taps: Apple ID sign-in, Trust, Developer Mode, ChatGPT sign-in. Confirm before installs.
- Pending facts: Tim's iOS version, PC awake, USB cable.

## Status
- 2026-12-25: GitHub fork via Muse connector failed 403 (integration not accessible). Local fork cloned to workspace/phone-control/poki-fork, branch squill/phone-control. GitHub fork/push still pending access route (browser fork or repository selection).
- Not installed on iPhone yet. No phone control verified yet.

## Scope: iOS full access (Tim, 2026-12-25)
Whole-phone control, not one app: see screen, open/switch apps, tap, swipe, scroll, type, Home, notifications/alerts handling, voice + chat tasks, saved skills. Requires Developer Mode + Automation Mode + local tunnel/VPN routing. Hard iOS limits stay: phone must be unlocked, Tim does Face ID/passcode/passwords, some banking/secure apps block screenshots, iOS permission prompts need Tim's tap. Approval gates for send/post/delete/pay remain Tim's rules, not app limits.

## Adding more repos later
Yes: fork/copy features from multiple repos into iOS Full Access over time, one module/branch at a time, test each. Check each repo license first: MIT/Apache/BSD can merge in with notices kept; GPL/AGPL code makes the combined app AGPL/GPL with source open; no license or proprietary = do not copy code, only learn from the idea and write our own. Keep a credits/licenses list per merged repo.
