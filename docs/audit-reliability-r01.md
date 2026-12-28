# Companion reliability audit — R01
Date: 2026-12-28. Baseline main e7a65667619391830570497c91f7e25bf8ddd7c7. Static audit of transport, HTTP, page lifecycle, settings, cache and alarms. No build, hardware reproduction or code changes. Severity is potential impact. Fixed sensor cadence 300 s; preserve watchface graphics; read-only dual-source CGM display.

## Findings
| ID | Severity | Evidence and consequence | Remediation |
|---|---|---|---|
| CP01 | Critical | shared/message.js:788–837 starts timeout only after handshake. page/index.js:387–429 sets updatingData before request; 282–285 skips future updates. Display path can wait forever. Hidden watchdog may navigate away but does not cancel request. | End-to-end deadline, reconnect and cancel, single-flight. |
| CP02 | High | app.js creates one MessageBuilder and connects onCreate, disconnects onDestroy; page:362–370 returns on disconnected state without reconnect. | Explicit reconnect on failure, reset handshake and session state. |
| CP03 | High | shared/message.js:795–837 asymmetric listener cleanup on timeout/error; 752–785 sessions expire only on completion/error. No bounded fragment lifetime or disconnect cleanup. | Unified cleanup, bounded reassembly, reject malformed/duplicate frames, cancel pending requests. |
| CP04 | High | app-side/index.js fetchInfo checks body only, not HTTP status/schema; no explicit HTTP deadline; default command ignored without response. | Validate status/body and schema, bounded request, explicit errors, exactly one reply. |
| CP05 | High | page:539–545 and 563–570 update conf in memory; 530–536 rereads disk on each check; config saved onDestroy:663–668. Old disk values can overwrite current metadata, causing incorrect scheduling. | Commit validated cache and metadata together, avoid stale reread. |
| CP06 | High | config.js:15–16 references shared default objects; 29–31 merges watchdripConfig/watchdripAlarmConfig instead of actual settings/alarmSettings. | Clone defaults, merge correct keys, schema migration. |
| CP07 | High | page:380–385 creates hidden watchdog; 420–428 finally navigates back too; 663–668 does not clear watchdog or progress timer. Late completion may navigate or touch destroyed widgets. | One completion path, clear timers, generation guard, cancel on destroy. |
| CP08 | High | page:578–605 cancels persisted alarm but does not reset system_alarm_id; new alarm only if null. UPDATE_LOCAL:339–347 does not rearm or check disable/useAppFetch. Sentinel string '-1' passes numeric comparison. | Verify alarm API semantics; explicit valid ID, cancel/rearm and settings checks. |
| CP09 | High | Cache path and metadata differ from face; legacy Path uses UTF-8, face shared/fs uses UTF-16. No shared commit protocol. | One data owner or explicit versioned bridge; verify permissions/encoding before enabling background parity. |
| CP10 | High | utils/path.js override removes file before writing, ignores write result; fetch allocates full file even with limit, ignores read count. page:403–405 parses but does not validate schema before marking success. | Bounded checked I/O, recoverable writes, validate payload. |
| CP11 | Medium-high | app-side onInit registers socket and request listeners; onDestroy empty. Lifecycle duplication depends on Zepp runtime. | Idempotent registration and cleanup using supported API, test restart. |
| CP12 | Medium | app-side logs complete CGM responses; page:398–400 logs error payload. | Redacted diagnostics only (timing, result code, sizes). |
| CP13 | Medium | page:304–313 uses 330 s sample-age and 120 s retry gate; ordinary refresh 600 s; alarm 180 s. Same sample may be counted as successful refresh. | Fixed 300 s sensor cadence, separate new-sample and transport success, bounded retries. |
| CP14 | Medium | page:187–239 settings menu assumes boolean; add_treatment_page:215–217 empty. | Explicit provider selector only if companion owns UI; no new treatment writes. |
| CP15 | Low | app-side sendToWatch unused; calls fetchInfo without ctx/url; fetchInfo finally return does not return result to caller. | Remove dead path or fix if needed; not active freeze evidence. |

## Cross-repository architecture
Face already declares app-side but stub; own appId 48971 vs companion 28962. Test standalone face app-side before deciding final topology. Preferred if hardware supports: face owns settings/cache/scheduler, own app-side provides HTTP adapters; companion not needed. Fallback: minimal companion bridge with explicit provider per request, face owns persistence; no mirrored phone setting needed in that design. Existing companion-only dual-source design remains alternative, not final decision. Preserve graphics, default WatchDrip, no Android APK changes. See docs/dual-source.md for HTTP contract and fixed cadence; its proposed settings mirror is conditional on companion-only architecture.

## Update behavior
Sensor 300 s fixed; companion checks every 10 s, age threshold 330 s, retry gate 120 s, ordinary refresh 600 s, optional alarm 180 s. These are polling policies, not sensor production rates. A response with unchanged timestamp must not reset new-sample deadline. Candidate retry 15–30 s near expected arrival, bounded then backoff; measure battery and provider delay before selecting. Never invent measurements or present old data as fresh.

## Validation
P0 CP01–CP10 before release; CP11–CP14 next. Reproduce missing handshake, no Bluetooth, delayed HTTP, HTTP error/invalid JSON, repeated sample, partial fragments, app/Zepp restart, page exit during fetch, hidden watchdog, alarm enable/disable/rearm, stale config, failed cache writes, source switch. Verify bounded memory/listeners, exactly one response/navigation, automatic recovery without manual restart, no health payload logs. Capture baseline WatchDrip and GDH fixtures (anonymized), test localhost on physical Mi Band 7, normal/AOD, 24–72 h soak, latency and battery. Actual field root cause remains unconfirmed. No unsupported API behavior assumed.

## Evidence
page/index.js blob 2182134f9e845952ae9f0c3fc7325a93f92995c8; shared/message.js 3f614daac148601772a29207aeae4220a0a6e07d; app-side/index.js 329b744199d759e3be576b0fe767bc28d915cd4c; app.js f84639fb5da8b7fb5c15d68cdcc9c2a657502dec; config.js 4e7bca8ba90e421ddf0cc11c0ecc10b8d1eef291; constants.js becbf0cf0a30e569106c76249dc94c630fdb2b69; utils/path.js fa5c98e7ece8a9f19a66ab859a6ecb1a41203893. Face report: https://github.com/ddamT3/watchdrip-face-miband7/blob/main/docs/audit-reliability-r01.md.
