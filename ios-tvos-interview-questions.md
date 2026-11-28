# Senior iOS/tvOS Developer – Interview Questions

Nov 28, 2026 · @Pankaj Chauhan

## How to use this guide

Use a 60–75 minute technical round: 10 min core screening, 35 min Nice-to-Have deep dive (pick 2–3 areas matching the candidate's CV), 20 min system design, 5–10 min their questions. Each question lists what a strong answer includes so any panel member can score it.

| Score | Meaning |
| --- | --- |
| 4 – Strong | Shipped it in production, explains trade-offs, cites real numbers or incidents |
| 3 – Solid | Correct and practical, some depth, minor gaps |
| 2 – Theoretical | Knows the terms, no hands-on detail or follow-up depth |
| 1 – Weak | Incorrect, vague, or cross-platform-only for a native question |

Red flags: no shipped tvOS app, cannot explain Focus Engine, treats DRM as "just a license URL", no crash or memory debugging story, has never owned a TestFlight / App Store release.

## 1. OTT, live streaming, VOD & enterprise media

1. **Walk me through the architecture of an OTT app you shipped on iOS and tvOS. What code was shared and what was platform-specific?**
   - Look for: shared Swift package for networking, models, player layer; separate UI (Focus on tvOS, touch on iOS); Top Shelf extension; clear module boundaries.
2. **How does live playback differ from VOD in AVPlayer?**
   - Look for: no fixed duration (`duration` is indefinite), seekable time ranges / DVR window, live edge handling, `automaticallyPreservesTimeOffsetFromLive`, `configuredTimeOffsetFromLive`, catching up after stalls.
3. **A user resumes a live stream after the app was backgrounded for 10 minutes. What should happen and how do you implement it?**
   - Look for: jump to live edge vs resume in DVR window, checking `seekableTimeRanges`, refreshing tokens, rebuilding the player item if the playlist expired.
4. **How do you implement "Continue Watching" across iPhone and Apple TV?**
   - Look for: periodic time observer, throttled progress sync to backend, conflict rules (latest timestamp wins), offline queue, TV Provider / Up Next integration.
5. **How do you implement Picture-in-Picture and AirPlay correctly?**
   - Look for: `AVPictureInPictureController`, audio session category `.playback`, background modes, restoring UI on PiP stop, `allowsExternalPlayback`, handling external screen state.
6. **How do you handle ads (SSAI vs CSAI) in a VOD or live stream?**
   - Look for: server-side stitching with ad markers (`EXT-X-DATERANGE`, SCTE-35), `AVPlayerInterstitialEventController` for client-side interstitials, disabling seek during ads, ad tracking beacons.
7. **What tvOS-specific features would you add to an enterprise media app?**
   - Look for: Top Shelf, `AVPlayerViewController` info panel customisation (`customInfoViewControllers`, `transportBarCustomMenuItems`), Siri Remote gestures, user profiles on tvOS, multi-user support.
8. **Tell me about the hardest production playback issue you fixed.**
   - Look for: concrete symptoms, logs / `AVPlayerItemErrorLog` / `accessLog` analysis, root cause, fix, and how they verified it in production.

## 2. HLS, adaptive bitrate, FairPlay DRM, CDN & secure delivery

1. **Explain the structure of an HLS stream: multivariant playlist, media playlists, segments. What tags matter most?**
   - Look for: `EXT-X-STREAM-INF` (BANDWIDTH, RESOLUTION, CODECS), `EXT-X-MEDIA` for audio/subtitle groups, `EXT-X-TARGETDURATION`, `EXT-X-KEY`, TS vs fMP4/CMAF segments.
2. **How does adaptive bitrate work in AVPlayer, and what can you control?**
   - Look for: AVPlayer picks variants automatically; `preferredPeakBitRate`, `preferredMaximumResolution`, `preferredForwardBufferDuration`; limiting bitrate on cellular; reading `accessLog` events for indicated/observed bitrate and switches.
3. **Users report frequent buffering on one CDN region. How do you investigate from the app side?**
   - Look for: `AVPlayerItemAccessLog` (stalls, observed bitrate, server address), `AVPlayerItemErrorLog`, `isPlaybackLikelyToKeepUp`, `timeControlStatus` + `reasonForWaitingToPlay`, segment timing with Charles/Proxyman, sending QoE metrics to backend, multi-CDN fallback.
4. **Walk me through the full FairPlay Streaming flow end to end.**
   - Look for: `EXT-X-KEY` with `skd://` URI; `AVContentKeySession` (preferred over resource loader); fetch FPS certificate → create SPC with `makeStreamingContentKeyRequestData` → send SPC + auth token to key server (KSM) → receive CKC → `AVContentKeyResponse`. Mention license expiry and renewal.
5. **How do you support offline downloads of DRM content?**
   - Look for: `AVAssetDownloadURLSession` / `AVAggregateAssetDownloadTask`, persistable content keys (`makePersistableContentKey`), storing keys securely, rental/expiry rules, tvOS has no offline download support.
6. **Why use AVContentKeySession instead of AVAssetResourceLoaderDelegate for keys?**
   - Look for: key pre-loading before playback (faster start), key rotation, better handling of multiple keys, offline keys, works with AirPlay.
7. **How do you protect stream URLs and keys beyond DRM?**
   - Look for: tokenised / signed CDN URLs with short expiry, cookie or header auth, certificate pinning, no keys or secrets in the bundle, Keychain for tokens, preventing screen capture (`isCaptured` / FairPlay blocks capture automatically), HDCP on external outputs.
8. **How do you add multiple audio tracks and subtitles, and remember the user's choice?**
   - Look for: `AVMediaSelectionGroup` via `loadMediaSelectionGroup(for: .audible / .legible)`, `select(_:in:)`, persisting language preference, `appliesMediaSelectionCriteriaAutomatically`, WebVTT in HLS, forced subtitles, accessibility (SDH/CC).
9. **What is Low-Latency HLS and when would you use it?**
   - Look for: partial segments (`EXT-X-PART`), preload hints, blocking playlist reload; used for live sports/events; trade-off is more requests and CDN support needed.

## 2a. CDN & HLS stream security (deep dive)

A secure HLS stream uses layers: HTTPS for transport, encryption of the video itself (AES-128 or FairPlay DRM), short-lived signed URLs at the CDN, and protected keys on the server. No single layer is enough.

### Certificates and keys required

| What | Who issues it | Where it is used | Why it is needed |
| --- | --- | --- | --- |
| TLS/SSL certificate (DV or OV) | A Certificate Authority, e.g. Let's Encrypt, DigiCert, AWS ACM | CDN edge, origin server, key server, API | Encrypts all traffic (HTTPS). Apple ATS needs TLS 1.2+, SHA-256, RSA 2048-bit or ECC 256-bit. |
| FairPlay Streaming (FPS) certificate | Apple, through the FPS Deployment Package (request from Apple Developer account) | Public certificate in the app (or downloaded); private key + ASk on the key server | Required for FairPlay DRM. The app uses it to create the SPC license request. |
| ASk (Application Secret key) | Apple, with the FPS package | Key server (KSM) only, never in the app | Lets the key server decrypt the SPC and build the CKC. |
| CDN signing key pair | You create it in the CDN (e.g. CloudFront key group, Akamai token key) | Backend signs; CDN verifies | Creates signed URLs / cookies / tokens so only logged-in users can fetch segments. |
| Content encryption key (AES-128) | Your packager or DRM vendor (e.g. AWS MediaPackage, EZDRM, BuyDRM, PallyCon) | Encrypts segments; delivered by the key server over HTTPS | Encrypts the video so a copied segment cannot be played. |
| Apple Distribution certificate + provisioning profile | Apple Developer account | Signing the iOS / tvOS app | Needed to ship the app. Not stream security, but candidates often mix them up. |

### Questions

1. **What are the ways to encrypt an HLS stream, and how do they differ?**
   - Look for: AES-128 (whole segment encrypted, key URL in `EXT-X-KEY`, easy but key can be fetched if URL is not protected); SAMPLE-AES (only media samples encrypted); FairPlay DRM (SAMPLE-AES / `cbcs` with `skd://` key, key never exposed to the app, hardware protected). For Android/web the same CMAF `cbcs` content uses Widevine/PlayReady (multi-DRM).
2. **If we use AES-128 instead of FairPlay, how do we stop someone downloading the key?**
   - Look for: key URL over HTTPS only, key endpoint needs an auth token / signed cookie, short key TTL, key rotation, no caching of key at CDN. Admit that AES-128 is not true DRM: a logged-in user can still extract the key.
3. **Which certificates do we need to deliver a FairPlay-protected HLS stream?**
   - Look for: TLS certificate on CDN, origin and key server; FPS certificate + private key + ASk from Apple; app downloads the FPS public certificate; key server keeps private key and ASk secure (HSM or secrets manager).
4. **How do signed URLs, signed cookies and token authentication work at the CDN? Which suits HLS?**
   - Look for: backend signs policy (path, expiry, sometimes IP) with private key; CDN verifies with public key. HLS has many segment files, so signed cookies or a path-wildcard token suit it better than signing every segment URL. Expiry should cover the playlist refresh but stay short (minutes to a few hours).
5. **A token in the URL query string lowers CDN cache hit ratio. How do you fix that?**
   - Look for: configure CDN cache key to ignore the token parameter, validate token at the edge, use cookies or headers instead, edge workers (CloudFront Functions, Akamai EdgeWorkers, Cloudflare Workers).
6. **How should CDN caching differ for live playlists, VOD playlists and segments?**
   - Look for: live media playlist TTL about half the target duration (e.g. 1–2 s); VOD playlists and all segments long TTL (days); never cache key responses or user-specific responses; origin shield to protect the origin.
7. **How do you stop people sharing a stream link or embedding it on another site?**
   - Look for: short token expiry, token bound to user/session/device, concurrent stream limits on backend, CORS + referrer rules (weak on their own), geo-blocking at CDN, watermarking (forensic watermark to trace leaks).
8. **What is certificate pinning, and what are its risks for a streaming app?**
   - Look for: app trusts only a known public key for API/key server; protects against man-in-the-middle; risk of outage when certificate rotates, so pin the public key with a backup key and have a remote kill switch. Usually pin API/license server, not every CDN domain.
9. **How would you set up multi-CDN failover in the app?**
   - Look for: backend returns ordered CDN list; on playback error (e.g. HTTP 403/5xx in `errorLog`) switch to next CDN URL and resume from same time; or DNS/steering-based switching; tokens valid on all CDNs.
10. **What is HDCP and when does it matter on Apple TV?**
    - Look for: protects the HDMI link to the TV; FairPlay content can require HDCP for HD/4K output; playback fails or drops quality without it; check `AVPlayerItem` errors for output protection.

## 2b. Ads in live streams and VOD

There are two ways to insert ads. **CSAI** (client-side): the app fetches ads and plays them in a separate player while the content is paused. **SSAI** (server-side): the server stitches ads into the HLS stream, so AVPlayer plays one continuous stream. Rule of thumb: **VOD often uses CSAI** (Google IMA SDK), **live almost always uses SSAI** (AWS MediaTailor, Google DAI), because live content keeps moving while the app is paused.

### Ad terms

| Short form | Full form | Use |
| --- | --- | --- |
| VAST | Video Ad Serving Template | XML that describes one ad: media file URLs, duration, skip offset, tracking URLs |
| VMAP | Video Multiple Ad Playlist | XML schedule of ad breaks: pre-roll at 0 s, mid-roll at 10:00, post-roll at end |
| Ad pod | A group of ads played back-to-back in one break | Shown to the user as "Ad 1 of 3" |
| Pre-roll / Mid-roll / Post-roll | Ad before / during / after the content | The 3 positions of an ad break |
| IMA | Interactive Media Ads (Google SDK) | iOS/tvOS SDK that handles CSAI and DAI |
| DAI | Dynamic Ad Insertion (Google) | Google's SSAI service |
| SCTE-35 | Ad-break cue standard | Marks where an ad break starts and ends in a live stream |
| Quartile tracking | Start, 25%, 50%, 75%, complete events | Proves to advertisers the ad was watched; drives billing |
| Snapback | Force the user back to a skipped mid-roll | Stops users seeking past ads |

### VOD with CSAI: integration steps (Google IMA example)

1. Add the IMA SDK (`GoogleInteractiveMediaAds`, separate pods for iOS and tvOS) via SPM/CocoaPods.
2. Create `IMAAdsLoader` once; create `IMAAVPlayerContentPlayhead` from the content AVPlayer so IMA knows the content time for mid-rolls.
3. Create `IMAAdDisplayContainer` with a view on top of the player view (the ad UI and clickable areas render here; on tvOS it needs a focusable view controller).
4. Request ads with `IMAAdsRequest(adTagUrl:)`. The ad tag returns VMAP (all breaks) or VAST (a single ad).
5. In `adsLoader(_:adsLoadedWith:)` get `IMAAdsManager`, set its delegate, call `initialize`.
6. Handle `adsManagerDidRequestContentPause`: **pause the content AVPlayer** and hide content controls. IMA plays the ad in its own player on top.
7. Handle `adsManagerDidRequestContentResume`: **resume the content AVPlayer** from where it stopped and restore controls.
8. Handle events: `LOADED`, `STARTED`, `FIRST_QUARTILE`, `MIDPOINT`, `THIRD_QUARTILE`, `COMPLETE`, `SKIPPED`, `ALL_ADS_COMPLETED`, and errors (on error, skip the ad and resume content).
9. On content end call `adsLoader.contentComplete()` so the post-roll plays.
10. Clean up: `adsManager.destroy()` when the screen closes to avoid leaks.

Apple-native alternative (no SDK): `AVPlayerInterstitialEventController` (iOS/tvOS 15+). You schedule `AVPlayerInterstitialEvent`s at given times with ad `AVPlayerItem`s. AVFoundation pauses the primary item, plays the interstitial player, and resumes the content automatically. Servers can also signal these in the playlist as HLS Interstitials (`EXT-X-DATERANGE` with `CLASS="com.apple.hls.interstitial"`).

### Why pause the content player during an ad?

- Content must not move forward, otherwise the user misses part of the video.
- Only one audio track should play; two players at once cause mixed audio.
- The exact content time is kept, so the content resumes from the same frame.
- It saves bandwidth and battery: the content buffer stops downloading during the ad.
- Content controls (seek, skip) are hidden so the user can't seek past the ad.
- The player state machine moves `playing → adPlaying → playing`, which keeps analytics clean (ad time is not counted as watch time).

### Live stream with SSAI: integration steps

1. Encoder inserts **SCTE-35** cues where the broadcaster has ad breaks.
2. The SSAI service (MediaTailor / Google DAI) reads the cues, calls the ad server (VAST), and replaces those segments with ad segments in a personalised playlist per viewer.
3. App requests a stream session from SSAI and gets the playlist URL (and a tracking URL).
4. AVPlayer plays it like any HLS stream. The content player is **not paused**, because the ad is part of the stream.
5. App detects ad breaks from `EXT-X-DATERANGE` / timed metadata (`AVPlayerItemMetadataOutput`) or the SSAI tracking API, then shows "Ad 1 of 3" and a countdown and hides the seek bar.
6. Tracking beacons (quartiles) are fired by the server or by the app using the tracking API.
7. When the break ends, the UI returns to normal. Content continues without any seek.

If CSAI is used on live (rare): pausing live means the stream moves on. On resume, either jump to the live edge (user misses content) or resume in the DVR window (user is behind live). That is why SSAI is preferred for live.

### Multiple ads in one break ("Ad 1 of 3")

- One ad break can be a **pod** of several ads, e.g. 3 × 15 s.
- With IMA, each ad has `adPodInfo.adPosition` (1, 2, 3) and `adPodInfo.totalAds` (3). Show "Ad 1 of 3" and the remaining break time.
- With SSAI, the tracking/metadata gives the avail (break) and each ad's start/end time.
- Each ad fires its own STARTED, quartile and COMPLETE events. The break ends only after the last ad (`CONTENT_RESUME_REQUESTED`).
- If one ad fails to load, skip only that ad and continue the pod. If all fail, resume content.
- Skip button appears per ad if the VAST has `skipoffset` (e.g. after 5 s). Skipping ad 1 moves to ad 2, not back to content.
- On tvOS, the Skip button must be focusable, and the Siri Remote Menu button should not exit the player mid-ad without a defined rule.

### Interview questions on ads

1. **What is the difference between CSAI and SSAI, and which would you use for live?**
   - Look for: CSAI = separate ad player, content paused, easy targeting but ad blockers and buffering at transitions; SSAI = stitched into stream, smooth, harder to block, best for live and Apple TV.
2. **Walk me through integrating Google IMA with AVPlayer for VOD.**
   - Look for: the 10 steps above, especially contentPause/contentResume, content playhead, and `contentComplete` for post-roll.
3. **Why must the content player be paused during a CSAI ad?**
   - Look for: the reasons in the list above.
4. **How do you show "Ad 1 of 3" and a countdown?**
   - Look for: `adPodInfo` in IMA or SSAI metadata; timer from ad duration minus current ad time.
5. **A user seeks from 2:00 to 30:00 past a mid-roll at 10:00. What happens?**
   - Look for: snapback rule: play the skipped break first, then jump to 30:00. Product decides whether all skipped breaks play or only the last one.
6. **The app goes to background during an ad. What should happen?**
   - Look for: ad pauses, IMA handles this; on return resume the ad, not the content; no completion beacon fired for unseen time.
7. **How do you detect an ad break in a live SSAI stream inside the app?**
   - Look for: `EXT-X-DATERANGE` tags, `AVPlayerItemMetadataOutput` / `AVPlayerItem.automaticallyLoadedAssetKeys`, or the SSAI tracking endpoint polled with the program date-time.
8. **What can go wrong with ads, and how do you handle it?**
   - Look for: ad timeout (cap at e.g. 5–8 s then skip), VAST error codes, black screen at transitions, audio volume jump between ad and content, ads blocked by DRM output rules, tracking double-fired; always fail open back to content.

## 3. QR-code auth, device pairing, iOS ↔ Apple TV, WebSockets & local discovery

1. **Design QR-code / device-code login for an Apple TV app.**
   - Look for: TV requests a device code + short user code from backend; shows QR (`CIFilter.qrCodeGenerator`) and the code; phone/web user logs in and approves; TV polls (with interval and expiry) or listens on a WebSocket; receives tokens; code is single-use and short-lived (OAuth 2.0 Device Authorization Grant).
2. **What are the security risks in QR login and how do you mitigate them?**
   - Look for: code phishing, brute-forcing short codes (rate limits, expiry), showing device name for confirmation on phone, binding tokens to the device, Keychain storage, revoke-device option.
3. **What other Apple TV sign-in options exist besides QR?**
   - Look for: Sign in with Apple, tvOS Keychain sharing / Associated Domains autofill from iPhone, TV Provider single sign-on (VideoSubscriberAccount), the system "Continue on iPhone" keyboard.
4. **How would an iPhone app discover and pair with an Apple TV on the same network?**
   - Look for: Bonjour via `NWBrowser` / `NWListener` (Network framework), service type `_myapp._tcp`, `NSLocalNetworkUsageDescription` + `NSBonjourServices` in Info.plist, local network permission prompt, pairing with a PIN or QR to establish trust, TLS / PSK for the channel. Also DeviceDiscoveryUI on tvOS for app-to-app connections.
5. **The iPhone acts as a remote for the TV app. Which transport would you use and why?**
   - Look for: local `NWConnection` (TCP/UDP or WebSocket over Network framework) for low latency on LAN; cloud WebSocket fallback when devices are on different networks; message protocol (JSON/Codable with version + type), heartbeat, reconnection.
6. **How do you build a reliable WebSocket client on iOS?**
   - Look for: `URLSessionWebSocketTask` or `NWConnection` with WebSocket options; ping/pong heartbeat; exponential backoff reconnect with jitter; resubscribing after reconnect; handling app background/foreground; message ordering and idempotency; thread-safety (actor).
7. **What happens to sockets when the app goes to background on iOS vs tvOS?**
   - Look for: iOS suspends the app soon after backgrounding, so connections drop; reconnect on foreground; use push / silent push for wake-up; tvOS apps also suspend when user leaves; playback audio background mode does not keep a socket alive by itself for non-playback work.
8. **Local network discovery works on Wi-Fi at home but fails in a corporate office. Why?**
   - Look for: client isolation / multicast blocked (mDNS), VLAN separation, permission denied for local network, firewall; fallback to cloud relay or manual code pairing.

## 4. Cross-device synchronized playback

1. **How would you keep playback in sync on an iPhone, iPad and Apple TV watching the same content?**
   - Look for: shared reference clock (server time with NTP-style offset estimation or host time), a leader device or server sends state (play/pause, media time, rate, timestamp), followers compute target position = media time + (now − timestamp) × rate, then correct drift.
2. **What AVFoundation APIs help with precise sync?**
   - Look for: `setRate(_:time:atHostTime:)` with `automaticallyWaitsToMinimizeStalling = false`, `CMClock` / `CMClockGetHostTimeClock`, `AVPlayer.sourceClock`, `AVPlaybackCoordinator` and `AVDelegatingPlaybackCoordinator` for custom (non-SharePlay) sync.
3. **How does SharePlay sync playback and how would you integrate it?**
   - Look for: GroupActivities framework, `GroupActivity` definition, `GroupSession`, `player.playbackCoordinator.coordinateWithSession(_:)`, handling suspensions (e.g. one user buffering), works on tvOS too.
4. **Two devices drift apart by 400 ms after 10 minutes. How do you correct it?**
   - Look for: periodic drift measurement; small drift → slight rate adjustment (e.g. 1.02×) to converge smoothly; large drift (above \~1 s) → hard seek; thresholds to avoid oscillation; accounting for network latency (RTT/2).
5. **One device starts buffering. What should the others do?**
   - Look for: policy decision — pause all and wait (watch party) vs let others continue and re-join (presentation); broadcast a "waiting" state; resume together with a scheduled future start time.
6. **How do you sync a live stream vs a VOD stream?**
   - Look for: VOD uses media time; live needs `EXT-X-PROGRAM-DATE-TIME` mapped to wall clock (`currentDate()` on the player item) so devices align on the same real-world moment.
7. **How would you test synchronized playback?**
   - Look for: measuring offset with audio/visual markers or logged timestamps, simulated latency/packet loss (Network Link Conditioner), many-device test, automated drift logging.

## 5. CI/CD, automated tests, crash analytics & monitoring

1. **Describe a CI/CD pipeline you set up for an iOS + tvOS app.**
   - Look for: Xcode Cloud, GitHub Actions, Bitrise or Fastlane; separate schemes/targets per platform; build → unit tests → UI tests → archive → upload to TestFlight; build-number automation; PR checks (SwiftLint, tests).
2. **How do you manage code signing and provisioning in CI?**
   - Look for: Fastlane match or App Store Connect API key + automatic signing, separate profiles for iOS and tvOS bundle IDs and extensions (Top Shelf, notification service), secrets in CI vault, never committing certificates.
3. **How do you write testable player code?**
   - Look for: protocol around AVPlayer so a mock can be injected, view model unit tests for state (loading, playing, error, ended), testing async code with `async` tests / expectations, no singletons.
4. **How do you UI-test tvOS Focus navigation?**
   - Look for: `XCUIRemote.shared.press(.right/.select)`, checking `hasFocus` on elements, accessibility identifiers, snapshot tests for focused states.
5. **Which crash and monitoring tools have you used, and what do you track for a media app?**
   - Look for: Firebase Crashlytics, Sentry, Xcode Organizer, MetricKit (`MXCrashDiagnostic`, hang diagnostics); playback QoE: start-up time, rebuffer ratio, playback failure rate, bitrate, DRM license errors; dashboards and alerts (e.g. Mux Data, Conviva, NPAW).
6. **A crash happens only in production, only on tvOS, 0.5% of sessions. Walk me through how you fix it.**
   - Look for: symbolicated crash logs (dSYM upload), breadcrumbs / custom keys, finding common device/OS/content, reproducing with the same stream, Instruments (Zombies, Address/Thread Sanitizer), fix + staged rollout + verifying crash-free rate.
7. **How do you release safely?**
   - Look for: TestFlight internal/external groups, phased release on App Store, feature flags / remote config, kill switches, min-supported-version force update, monitoring the first 24–48 hours.

## 6. Core screening (must-have checks, 10 min)

Use these to confirm real tvOS and AVFoundation experience before the deep dive.

1. **Which tvOS app did you ship? Share the App Store link and the parts you built.**
   - Look for: a real, live tvOS app and specific ownership, not just "the team built it".
2. **How does the Focus Engine decide what gets focus next? How do you control it?**
   - Look for: `canBecomeFocused`, `preferredFocusEnvironments`, `setNeedsFocusUpdate()` + `updateFocusIfNeeded()`, `UIFocusGuide` for gaps, `didUpdateFocus(in:with:)`, `.focusable()` / `@FocusState` / `focusSection()` in SwiftUI.
3. **How do you handle the Siri Remote Menu/Back button and play/pause press?**
   - Look for: `pressesBegan/Ended` with `UIPress.PressType.menu / .playPause`, gesture recognizers with `allowedPressTypes`, `onExitCommand` / `onPlayPauseCommand` in SwiftUI, not trapping the user on the root screen.
4. **What AVPlayer state would you observe to show a loading spinner correctly?**
   - Look for: `timeControlStatus` (`.waitingToPlayAtSpecifiedRate`), `AVPlayerItem.status`, KVO or Combine publishers, removing observers to avoid leaks.
5. **How do you avoid retain cycles in a player screen?**
   - Look for: `[weak self]` in time observer and notification closures, removing the periodic time observer, invalidating KVO tokens, checking with Memory Graph Debugger / Leaks.
6. **How do you use Swift concurrency safely with UI and player updates?**
   - Look for: `@MainActor` for UI, actors for shared state, `Task` cancellation, avoiding data races (Sendable), async loading of asset properties (`load(.duration)`).
7. **Objective-C: when have you had to work with it?**
   - Look for: legacy modules, bridging headers, nullability annotations, `@objc` exposure, SDKs written in Obj-C.

## 7. System design exercise (20 min) and scorecard

**Prompt:** "Design an enterprise live-event app for iPhone and Apple TV. Users log in on Apple TV by scanning a QR code with their phone. The phone can act as a remote. Streams are HLS with FairPlay. A presenter can start a 'watch together' session so everyone sees the same frame. Leadership wants to know playback quality in real time."

A strong candidate covers:

- **Modules:** shared Swift package (networking, auth, player core, analytics), platform UI targets, Top Shelf extension.
- **Auth:** device-code flow, Keychain, token refresh, device revoke.
- **Playback:** AVPlayer + AVContentKeySession, signed CDN URLs, audio/subtitle selection, live edge handling, LL-HLS if latency matters.
- **Remote + sync:** Bonjour/Network framework locally, cloud WebSocket fallback, shared clock, drift correction, buffering policy.
- **Observability:** QoE events (start time, stalls, errors, bitrate), crash reporting, dashboards and alerts.
- **Trade-offs:** what they would build first, and what they would leave out of v1.

**Scorecard** (score 1–4 using the rubric at the top):

| Area | Score (1–4) | Notes |
| --- | --- | --- |
| Core tvOS / Focus / Siri Remote |  |  |
| AVFoundation playback |  |  |
| OTT / live / VOD |  |  |
| HLS, ABR, FairPlay, CDN |  |  |
| QR auth, pairing, WebSockets, discovery |  |  |
| Synchronized playback |  |  |
| CI/CD, testing, monitoring |  |  |
| System design |  |  |
| Communication & ownership |  |  |

**Hiring bar:** 3+ on core tvOS and AVFoundation is required. Nice-to-have areas raise the level: two or more areas at 3+ points to a strong senior hire.

## 8. Architecture & design patterns (Q&A)

1. **MVC vs MVVM vs VIPER vs Clean Architecture vs TCA: which would you choose for an iOS + tvOS media app?**
   - **Answer:** MVC is quick but leads to "Massive View Controller". MVVM moves logic and state into a testable ViewModel and fits SwiftUI and Combine well. VIPER splits into View, Interactor, Presenter, Entity, Router, which is very testable but adds a lot of boilerplate. Clean Architecture adds layers (Presentation → Domain/Use cases → Data/Repositories) with dependencies pointing inward. TCA (The Composable Architecture) gives a single state + reducers, but has a learning curve. A good pick: **MVVM + Coordinator + Clean layers**, with shared Domain/Data in a Swift package and separate UI per platform.
2. **What is the Coordinator pattern and why use it on tvOS?**
   - **Answer:** A Coordinator owns navigation, so view controllers don't push or present each other. This makes screens reusable across iOS and tvOS, keeps deep links in one place (a deep link becomes "coordinator.show(.player(id))"), and simplifies the different back-navigation rules of the Siri Remote Menu button. In SwiftUI the same idea is a Router object holding a `NavigationPath`.
3. **How do you do dependency injection in Swift without a framework?**
   - **Answer:** Constructor injection with protocols (e.g. `init(api: CatalogAPI, player: PlayerProtocol)`), a composition root (AppContainer) built at launch, and factories for screens. Swap real services for mocks in tests and previews. Frameworks like Swinject or Factory are optional. Avoid hidden singletons because they make tests and parallel features hard.
4. **How would you model the video player as a state machine?**
   - **Answer:** Define states: `idle → loading → readyToPlay → playing ⇄ paused ⇄ buffering → ended`, plus `failed(Error)`. Events (load, play, pause, stall, itemEnded, error, adBreakStart) move between states, and only valid transitions are allowed. The UI renders from the state only. Benefits: no impossible states (spinner + error at once), easy logging of QoE, simple unit tests.
5. **Which design patterns appear in a media app, and where?**
   - **Answer:** **Facade** – one `PlayerService` hides AVPlayer, DRM, analytics and ads. **Strategy** – swap DRM (FairPlay vs clear), CDN or ABR rules at runtime. **Adapter** – wrap third-party SDKs (analytics, ads) behind your own protocol. **Observer** – KVO/Combine/`AsyncStream` for player events. **Repository** – one place that decides cache vs network for catalog data. **Factory** – build platform-specific screens. **Delegate** – AVContentKeySession, WebSocket callbacks.
6. **What is the Repository pattern and how does it help with caching?**
   - **Answer:** The ViewModel asks `CatalogRepository.home()` and doesn't know where data comes from. The repository returns cached data immediately (memory/disk), then refreshes from the network and updates (stale-while-revalidate). Swapping storage (Core Data, SwiftData, files) doesn't affect the UI.
7. **How would you modularize a large app shared between iOS and tvOS?**
   - **Answer:** Swift Package Manager modules: `Core` (utilities, logging), `Networking`, `Auth`, `PlayerKit`, `Analytics`, `DesignSystem`, and `Feature*` modules (Home, Details, Search, Settings). Feature modules depend on interfaces, not on each other. Use `#if os(tvOS)` only in small UI pieces. Benefits: faster builds, clear ownership, parallel team work, reusable player across apps.
8. **How do you apply SOLID principles in practice in Swift?**
   - **Answer:** S – one responsibility per type (a ViewModel doesn't parse JSON). O – add a new CDN via a new Strategy, not by editing a switch. L – any `PlayerProtocol` mock behaves like the real one. I – small protocols (`Playable`, `Seekable`) instead of one huge one. D – depend on protocols, inject concrete types at the composition root.
9. **How do you handle shared mutable state safely with Swift concurrency?**
   - **Answer:** Put shared state in an `actor` (e.g. token store, download queue), keep UI-facing state on `@MainActor`, make models `Sendable`, avoid `DispatchQueue` + locks mixed with async/await, and use `Task` cancellation when the user leaves a screen.
10. **How do you add feature flags and remote config to the architecture?**
    - **Answer:** A `FeatureFlags` protocol injected everywhere, backed by Firebase Remote Config / LaunchDarkly / your backend, with local defaults and caching. Use it for gradual rollouts, A/B tests and kill switches (e.g. turn off a new player engine without an App Store release).

## 9. System design (Q&A with model answers)

Ask one per interview. A good candidate first asks clarifying questions (users, platforms, scale, offline, DRM), then draws layers, then talks trade-offs.

1. **Design a Netflix-style OTT app for iPhone and Apple TV.**
   - **Answer:** Layers: UI (UIKit/SwiftUI per platform) → ViewModels → Use cases → Repositories → API client + cache. Shared packages: Auth, Catalog, PlayerKit, Analytics. Home screen is server-driven (rails of content from a layout API) so content can change without releases. Images via a cache (memory + disk, downsampled for TV sizes). Playback via `PlayerKit` (AVPlayer + FairPlay + QoE events). Continue Watching synced through a progress API. tvOS extras: Top Shelf, focus-friendly grids, profile switching. Scale concerns: CDN for images and video, pagination, prefetching the next rail.
2. **Design a reusable Player SDK used by several company apps.**
   - **Answer:** Public API is small: `load(asset:)`, `play()`, `pause()`, `seek(to:)`, `selectAudio/subtitle`, plus a state stream (`AsyncStream<PlayerState>`). Inside: AVPlayer wrapper, DRM module (AVContentKeySession, pluggable license server), ads module (SSAI markers), analytics adapter, error mapping to friendly codes. Distributed as an SPM package / XCFramework with semantic versioning. Plugins via protocols so apps add their own analytics. Includes a sample app and unit tests for the state machine.
3. **Design an offline download manager for DRM videos (iOS only).**
   - **Answer:** `AVAssetDownloadURLSession` with a background configuration, a queue stored in an `actor` + local DB (status, progress, expiry). Persistable FairPlay keys requested before or during download and stored securely. Handles pause/resume, app kill (session restores tasks), low storage, Wi-Fi-only setting, license expiry and renewal, and deleting expired content. UI observes progress via Combine/AsyncStream. Note: tvOS doesn't support downloads.
4. **Design playback analytics (QoE) for leadership dashboards in real time.**
   - **Answer:** The app emits events (playStart, firstFrame, stall start/end, bitrateChange, error, end) with session ID, device, CDN, and timestamps. Events are batched (e.g. every 10 s or 20 events), stored to disk if offline, and sent to an ingestion API or a vendor (Mux, Conviva). The backend computes start-up time, rebuffer ratio, error rate per CDN/region. App-side rules: never block playback, sample heavy events, respect privacy (no personal data, ATT consent where needed).
5. **Design live comments / reactions over a live stream.**
   - **Answer:** WebSocket connection per event room; messages carry the stream's program date-time so comments align with video. Reconnect with backoff, resubscribe, fetch missed messages by last message ID. Throttle rendering (e.g. max 10 messages/second) and batch UI updates on the main actor. Moderation and rate limits on the server. tvOS shows a read-only side panel; iPhone allows typing.
6. **Design QR login + iPhone remote for Apple TV (combined).**
   - **Answer:** TV gets a device code and shows a QR; phone scans, user approves, server issues tokens to TV over polling or WebSocket. After login, phone and TV discover each other with Bonjour (Network framework) on LAN; if not on the same network, both connect to a cloud WebSocket room keyed by account + device ID. Commands are small JSON messages (play, pause, seek, select). All channels use TLS; pairing confirmed by a code shown on TV.
7. **How do you design for poor networks (India: 3G/4G, frequent drops)?**
   - **Answer:** Cap starting bitrate on cellular, fast start with a low variant, `preferredForwardBufferDuration` tuned, retry with exponential backoff, multi-CDN failover, cache API responses and images, show cached home screen offline, small payloads (pagination, compressed JSON), clear retry UI instead of silent failures.
8. **How do you design image loading and caching for large TV grids?**
   - **Answer:** Two-level cache (NSCache memory + disk with size limit and LRU eviction), downsample to the cell size (ImageIO) to save memory, prefetch with `UICollectionViewDataSourcePrefetching`, cancel requests for cells that scroll away, request CDN-resized images (width param), placeholder colors. Libraries like Kingfisher or Nuke are fine if the candidate knows what they do inside.

**How to score a design answer:** clarifies requirements first, draws clear layers, picks patterns with a reason, covers failure cases (offline, token expiry, CDN error), mentions testing and monitoring, and states trade-offs.

## Glossary: short forms used in this guide

| Short form | Full form | Use |
| --- | --- | --- |
| ABR | Adaptive Bitrate | Player switches video quality up or down based on network speed |
| AES-128 | Advanced Encryption Standard, 128-bit key | Basic HLS encryption of whole segments |
| ASk | Application Secret key | Apple-issued secret on the key server for FairPlay; never in the app |
| ATS | App Transport Security | iOS rule that forces HTTPS with strong TLS settings |
| CA | Certificate Authority | Company that issues TLS/SSL certificates (DigiCert, Let's Encrypt) |
| CBC / CBCS | Cipher Block Chaining / CBC with pattern Subsample encryption | Encryption modes; `cbcs` is used by FairPlay and shared with Widevine/PlayReady |
| CDN | Content Delivery Network | Servers worldwide that cache and deliver video close to users (Akamai, CloudFront, Cloudflare) |
| CENC | Common Encryption | Standard so one encrypted file works with several DRMs |
| CKC | Content Key Context | Key server's reply to the app, holding the decryption key for FairPlay |
| CMAF | Common Media Application Format | One fMP4 segment format usable by both HLS and DASH |
| CORS | Cross-Origin Resource Sharing | Browser rule controlling which websites can load your stream |
| CSAI / SSAI | Client-Side / Server-Side Ad Insertion | Ads added by the app / stitched into the stream by the server |
| DASH | Dynamic Adaptive Streaming over HTTP | Streaming format used mostly on Android and web |
| DRM | Digital Rights Management | Protects content so only licensed users and devices can play it |
| DV / OV / EV | Domain / Organization / Extended Validation | Levels of TLS certificate checks; DV or OV is enough for streaming |
| fMP4 | Fragmented MP4 | Modern HLS segment format (alternative to TS) |
| FPS | FairPlay Streaming | Apple's DRM for HLS on iOS, tvOS, macOS, Safari |
| HDCP | High-bandwidth Digital Content Protection | Protects video over HDMI from Apple TV to the TV |
| HLS | HTTP Live Streaming | Apple's streaming format: `.m3u8` playlists + small video segments |
| HMAC | Hash-based Message Authentication Code | Common way to sign CDN tokens |
| HSM | Hardware Security Module | Secure hardware for storing private keys and the ASk |
| HTTPS | Hypertext Transfer Protocol Secure | HTTP encrypted with TLS |
| JWT | JSON Web Token | Signed token for API, license and CDN authentication |
| KSM | Key Security Module | FairPlay key server that turns SPC into CKC |
| LL-HLS | Low-Latency HLS | HLS with 2–5 s delay for live events |
| m3u8 | MP3 URL playlist, UTF-8 | File extension of HLS playlists |
| mDNS | Multicast DNS | Protocol behind Bonjour for finding devices on a local network |
| OTT | Over-The-Top | Video delivered over the internet instead of cable/satellite |
| PiP | Picture-in-Picture | Small floating video while using other apps |
| PoP | Point of Presence | A CDN location / edge server city |
| QoE | Quality of Experience | Playback quality metrics: start time, buffering, errors |
| SCTE-35 | Society of Cable Telecommunications Engineers standard 35 | Markers for ad breaks in live streams |
| SKD | Streaming Key Delivery | `skd://` key URI scheme for FairPlay in the playlist |
| SPC | Server Playback Context | License request the app creates and sends to the key server |
| SSL / TLS | Secure Sockets Layer / Transport Layer Security | Encryption for network traffic; TLS replaced SSL (use TLS 1.2+) |
| TS | Transport Stream (MPEG-2 TS) | Older HLS segment format |
| TTL | Time To Live | How long the CDN caches a file or how long a token stays valid |
| VOD | Video On Demand | Recorded content users play anytime |
