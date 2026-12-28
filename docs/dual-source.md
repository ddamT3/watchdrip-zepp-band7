# Dual Source — WatchDrip+ / GlucoDataHandler

Date: 2026-12-28. Status: design proposal based on static source inspection; implementation and hardware validation pending.

## Objective
Extend this ZeppOS companion miniapp to support two selectable Android CGM data sources, preserving the existing watchface graphics (ddamT3/watchdrip-face-miband7), while allowing functional refactoring. No modification of Zepp Android, band firmware, or Android provider APKs. Keep app ID 28962, existing CMD_GET_INFO protocol and WatchDrip+ as default for backward compatibility. This is read-only CGM display, not a therapeutic control path.

## Mandatory CGM cadence constraint
The sensor produces one new measurement every 5 minutes (300 seconds). This is a fixed project requirement, not a configurable or automatically detected sampling interval. Both providers and all architecture alternatives must respect it. Provider delivery may be delayed relative to the measurement timestamp; distinguish sensor cadence, HTTP polling, retries and display refresh. Schedule acquisition around the last actual measurement timestamp plus 300 seconds; if the next measurement is not yet available, use bounded retries without treating the same timestamp as a new sample. Retry timing and power impact require hardware validation. Missing samples must not be fabricated. GDH one-minute history capability is outside the target sensor cadence and is not a requirement for this project.

## Modular architecture — user requirement (2026-12-28)
Two independently maintainable functional modules with a fixed, versioned, provider-neutral interface are required. A third logical settings module is proposed; separate installation is not required.

1. App-side / data service: owns provider adapters, HTTP acquisition, normalization and capability reporting. Adding a source implementing the existing contract must require changes only within this module, including its provider registry. No provider-specific logic in the renderer. The device-side transport, cache and fixed 300 s scheduler belong to the data-service boundary, not the graphical renderer; physical placement depends on platform feasibility.
2. Pure watchface: owns graphical layout, widgets, local battery/time, AOD and rendering of normalized data. Graphic-only changes must not require changes to provider adapters or transport. Preserve existing graphics initially.
3. Settings/options: independent logical configuration component, preferably on the band; owns persistent user preferences, separates source selection from display options, and exposes a stable configuration interface. Source options should be driven by the provider registry rather than hardcoded in the renderer. Packaging and UI location remain open. No duplicated independent source preferences.

### Stable interface and optional capabilities
Define a versioned contract with current measurement (glucose value, original measurement timestamp, explicit units, trend or explicit unknown), validity/freshness and source identity. Delta, history, thresholds, treatment/pump information are optional. A provider can expose only current CGM and trend, as in the user-described GDH complication pattern on more advanced watches; tapping a complication may open a separate graph, but history availability must never be assumed. This example is a user-provided design motivation, not a verified API contract for those watches. Report history capability separately from history availability (unsupported, available, temporarily unavailable). Never fabricate history, delta or trend; never retain graph data from a previous provider. When history is absent, keep current measurement rendering functional and hide/clear graph or indicate unavailable; final graphical fallback to be agreed. A provider with history may supply it inline or through an optional history request; renderer consumes only normalized data. Preserve existing graph format through a compatibility adapter. Define exact schema/version, error codes, capability discovery and compatibility tests before implementation. New providers within the contract and graphics-only changes must pass independent-module regression tests.

### Deployment decision
First test standalone watchface app-side with separate experimental App ID and existing graphics, then remove only the band miniapp for final autonomy test. If supported, consider new private repository cgm-face-miband7 (proposed name, not created); otherwise retain minimal companion bridge. Both deployments must preserve the same logical boundaries. With a modified face, provider ID can be sent in each request, avoiding phone-side settings mirror. The legacy companion-only design below is conditional, not the selected architecture.

## Architecture
WatchDrip+ Android (127.0.0.1:29863/info.json?graph=1) OR GlucoDataHandler (127.0.0.1:17580) -> app-side provider adapter inside Zepp Android -> existing JSON result envelope -> watchface. The miniapp page runs on the band; app-side runs on the phone. Existing watchface can invoke app-side directly, without opening the miniapp page. Preserve original WatchDrip path, including existing optional commands.

## Settings and persistence (legacy companion-only alternative)
User selects one source in the miniapp Settings on the band, not in an independent phone UI. Miniapp owns the user-facing setting and persists it in its existing config.json. Proposed implementation: synchronize a copy to app-side persistent settingsStorage through CMD_SET_PROVIDER with ACK and CMD_GET_PROVIDER for reconciliation. The phone copy is needed because direct watchface requests do not carry the provider. No two independent user settings. Validate ZeppOS 1.0 settingsStorage availability and lifecycle on source 263 before relying on it. Commit the selected setting only after ACK; handle disconnected state, lost ACK, retries, restart and disagreement explicitly. Do not silently switch provider on failure. Clear or invalidate provider-specific caches on switch; guard against late responses from the previous source. Existing settings UI toggles booleans; implement an explicit mutually exclusive selection, not two independent toggles. Existing config migration/merge needs review (settings versus watchdripConfig names); preserve existing preferences.

## GDH HTTP contract
Source inspected: pachi81/GlucoDataHandler commit 3c5715c307e2f20529574dd726d88f29d63009c0, mobile/src/main/java/de/michelinside/glucodatahandler/xdripserver/XDripServer.kt and XDripSvgEntry.kt.
- Server disabled by default; enable local xDrip-compatible server, port 17580, localhost by default. Avoid LAN exposure; check conflicts with other xDrip-compatible servers.
- GET /sgv.json?count=24&brief_mode: date (epoch ms), sgv (integer), delta (numeric), direction (string). Default count 24; brief_mode is presence-based. Historical entries may omit delta/direction. Optional sensor parameter. Empty data can return literal Error with HTTP 200. Validate status, JSON shape, finite values and timestamps.
- History cadence depends on GDH setting: one-minute samples or filtered approximately five-minute samples (at least 270 s separation). Select count/window accordingly, sort/deduplicate, do not invent missing points. Verify actual stored glucose units and ordering against runtime fixtures.
- GET /status.json: settings.units, bgHigh, bgLow; thresholds normalized to mg/dL in inspected source. Verify unit semantics with both GDH display settings.
- GET /pebble: current glucose, trend, IOB/COB; not needed for core face. Do not rely on its bgdelta (single-sample implementation may yield zero).
- No image download or treatment-write endpoint in inspected server. Optional authentication for LAN mode is not needed for default local access.

## Output contract
Preserve response envelope {result: JSON.stringify(payload)} and existing error envelope. Fields: bg.val string, bg.delta signed integer string (do not fabricate zero when unavailable), bg.trend supported identifier, bg.time original measurement epoch ms, bg.isHigh/isLow from validated thresholds, bg.isStale based on actual age; status.now phone time, status.isMgdl true for normalized mg/dL, status.bat empty if unavailable. Unknown optional treatment/pump/external values must remain unknown, not invented. Validate trend mapping (DoubleUp, SingleUp, FortyFiveUp, Flat, FortyFiveDown, SingleDown, DoubleDown; safe unknown fallback) and delta semantics for one-minute data and out-of-range values. Preserve LOW/HIGH semantics only when supported by evidence. Do not present invalid or stale values as fresh.

Graph is rendered by watchface, not fetched as image. Output graph={start,end,fuzzer:0,lines:[...]}; each line has name,color,points:[[epochMs,glucose],...] . Groups lineHigh, lineLow (two threshold endpoints), high, inRange, low (classified measured samples). Match existing graph window and colors against real WatchDrip fixtures; no interpolation of missing measurements. Watchface viewport 40–400 mg/dL; AOD does not draw graph. Face battery is local hmSensor BATTERY, independent of provider. Local bitmap assets remain unchanged. Test mode remains independent.

## Existing compatibility and caveats
Direct fetch is default; both direct and miniapp fetch use CMD_GET_INFO, configured timeout 5000 ms after handshake; R01 audit found handshake is not covered, so implement a true end-to-end deadline. Fetch GDH history and status in parallel where supported; cache validated thresholds with bounded lifetime, never hide missing/invalid status. Measure end-to-end latency and BLE payload size; retain timeout unless evidence requires change.
Face normal control timer 10 s, AOD 30 s, ordinary fetch 10 min, sensor-age check 5 min 10 s, stale threshold 13 min. Companion sensor-age check 5 min 30 s; alarm interval 3 min. Preserve measurement timestamps; redesign polling around the fixed 300 s cadence as specified above.
Pre-existing discrepancy: face uses /storage/watchdrip/info.json and hmFS.SysPro configuration/update flags; companion uses /storage/js_apps/data/watchdrip/info.json and config.json. Use app fetch/background mode cannot be certified from static inspection; test baseline and reconcile within companion if possible. Direct fetch is initial supported path; do not claim background parity until tested.
CMD_GET_IMG/get_img.php is unrelated to face assets or graph; preserve for WatchDrip only, return explicit unsupported for GDH. CMD_PUT_TREATMENTS exists for WatchDrip, but add_treatment_page is unimplemented; no GDH write support and no new treatment controls. IOB/COB optional read-only fields may be evaluated separately.

## Proposed changes
app-side/index.js: dispatcher and provider configuration commands.
app-side/providers/watchdrip.js: preserve existing HTTP behavior.
app-side/providers/glucodatahandler.js: read-only fetch and normalization.
utils/config/constants.js, global-constants.js: commands, defaults, endpoints.
utils/watchdrip/config.js, page/index.js, localization: persistent setting, ACK/reconciliation and UI.
app.json: bump version code/name for actual release, preserve app ID and targets.
These are legacy companion-only changes; the modular architecture above supersedes the earlier prohibition on functional watchface changes.

## Validation / acceptance
1. Capture baseline WatchDrip response and verify unchanged behavior before/after refactor.
2. Unit fixtures: normal/high/low, unknown trend, signed delta, both unit settings, five-minute sensor history and unexpected provider cadence, empty/Error/malformed JSON, stale/future timestamps, missing thresholds, disconnection, graph gaps, bounded payload.
3. Build with known Zeus CLI 1.8.2, target mi-band7-intl (deviceSource 263), preview QR via Zepp developer mode. Use static face during transfer if BLE congestion occurs.
4. Real phone: enable GDH localhost server; verify app-side access, timeout, normal display, graph, AOD, stale and reconnect. Compare values and timestamps to GDH.
5. Switch both directions; verify persistence after miniapp/band/phone restart and update, lost ACK, no BLE, no mixed-source data or silent fallback.
6. Verify existing WatchDrip optional commands and baseline background/useAppFetch behavior; document any remaining limitation.
7. Confirm preserved graphics, independent module changes, no new Android APK, no therapeutic writes. Test a current-only provider and unavailable history without renderer failure. Release only after regression and hardware evidence.

## References
- https://github.com/ddamT3/watchdrip-face-miband7/blob/main/utils/watchdrip/watchdrip.js (direct requests, graph, cache, test mode)
- https://github.com/ddamT3/watchdrip-face-miband7/blob/main/utils/watchdrip/watchdrip-data.js (payload and stale logic)
- https://github.com/ddamT3/watchdrip-face-miband7/blob/main/watchface/mi-band7/index.js (battery and graph rendering)
- app-side/index.js, page/index.js, utils/watchdrip/config.js, utils/config/global-constants.js, utils/config/constants.js, app.json in this repository.
- https://github.com/pachi81/GlucoDataHandler/blob/3c5715c307e2f20529574dd726d88f29d63009c0/mobile/src/main/java/de/michelinside/glucodatahandler/xdripserver/XDripServer.kt

Estimated effort discussed: 10–16 hours, provisional and dependent on runtime findings. No implementation or hardware tests performed as part of this document.
