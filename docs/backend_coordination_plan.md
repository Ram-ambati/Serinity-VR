# Serenity VR — Frontend ↔ Backend Coordination Plan

> **Purpose:** Align the React clinician dashboard (`serenity-dashboard`) with the Spring Boot backend (`serenity-backend`) so both branches integrate cleanly on the first merge.
> **V1 Sensor Scope:** **MAX30102 only** (Heart Rate, SpO2, and optional HRV derived from PPG). GSR/EDA is out of scope for V1 (left optional for future use).

---

## 1. Local Dev Defaults & CORS

| Service | Proposed Default URL | Notes |
| :--- | :--- | :--- |
| React Dashboard (Vite) | `http://localhost:5173` | Env-configurable via `.env` |
| Backend REST API | `http://localhost:8080/api` | `VITE_API_URL` |
| Backend WebSocket | `ws://localhost:8080/ws/telemetry` | `VITE_WS_URL` (update if using STOMP) |

**Required CORS config (Spring Boot):**
- Allow origin `http://localhost:5173` (and configurable prod origin via env/property).
- Allow methods: `GET`, `POST`, `PATCH`, `OPTIONS`.
- Allow headers: `Content-Type`, `Authorization` (if auth is added later).
- Allow WebSocket origin `http://localhost:5173`.

---

## 2. Decisions Needed From Backend Team

Please reply with your choice on each before we finalize the dashboard WebSocket client:

1. **WebSocket protocol:** Plain **raw JSON WebSocket** (recommended — zero extra client deps) or **STOMP / SockJS**?
2. **Session scoping:** One global live stream endpoint (broadcasting `sessionId` inside each message) or per-session path (`/ws/sessions/{sessionId}`)?
3. **Authentication:** Open for local V1 demo, or JWT/token required?
4. **HRV (`hrvRmssdMs`):** Will the backend/ESP32 compute RMSSD from MAX30102 beat-to-beat intervals in V1, or send `null`/omit it initially?
5. **Clinician override / session control:** Should the dashboard have endpoints to start/pause/end a session or manually trigger a VR scene calming override, or is the dashboard **read-only** in V1?
6. **Database timestamps & IDs:** Confirm UTC ISO-8601 strings (`2026-12-21T05:15:30Z`) and string UUIDs (or numeric IDs) for `sessionId` and event `id`.

---

## 3. Real-Time WebSocket Contract (Target: ~1 Hz)

Even if the ESP32 publishes at a higher sampling rate via MQTT, sending smoothed/downsampled telemetry at **~1 message per second** to the dashboard keeps charts crisp and lightweight.

All messages share a simple envelope:

```json
{
  "type": "biometric | adaptation | session_status | error",
  "timestamp": "2026-12-21T05:15:30.120Z",
  "sessionId": "sess-019",
  "payload": { }
}
```

### 3.1 `biometric` (MAX30102 Live Telemetry)

```json
{
  "type": "biometric",
  "timestamp": "2026-12-21T05:15:30.120Z",
  "sessionId": "sess-019",
  "payload": {
    "heartRateBpm": 88,
    "hrvRmssdMs": 34.2,
    "spo2Percent": 98,
    "arousal": "medium",
    "signalQuality": 92,
    "sensorConnected": true,
    "baselineHeartRateBpm": 72
  }
}
```

| Field | Type | Required | Notes |
| :--- | :--- | :--- | :--- |
| `heartRateBpm` | `number` | Yes | Validated integer/float (e.g. `30–220`). Send `null` if finger removed. |
| `hrvRmssdMs` | `number \| null` | No | Optional from MAX30102 PPG; omit or `null` if not computed yet. |
| `spo2Percent` | `number \| null` | No | **Passive hardware readout only** — do *not* feed into anxiety/arousal logic or Ollama anxiety prompts. |
| `arousal` | `"low" \| "medium" \| "high"` | Yes | Computed by backend rules/AI from HR (and HRV if present). |
| `signalQuality` | `number` (`0–100`) | No | Helps dashboard warn clinician about motion artifacts / poor contact. |
| `sensorConnected` | `boolean` | Yes | `false` triggers sensor-detached banner instead of frozen chart. |
| `baselineHeartRateBpm` | `number \| null` | No | Resting baseline for delta display in KPI card. |
| `gsrMicroSiemens` | `number \| null` | Future | Reserved optional field only — not required in V1. |

### 3.2 `adaptation` (VR Scene Adaptation Event)

Sent whenever the backend (rule engine or Ollama) dispatches a command to Unity VR:

```json
{
  "type": "adaptation",
  "timestamp": "2026-12-21T05:15:42.000Z",
  "sessionId": "sess-019",
  "payload": {
    "id": "evt-104",
    "trigger": "Sustained elevated HR (+18 bpm over baseline for 15s)",
    "action": "Soften ambient lighting and lower crowd volume by 30%",
    "scene": "Public Speaking Hall",
    "mode": "implicit",
    "source": "rule_engine"
  }
}
```

- `mode`: `"explicit"` (visible calming cue, e.g. breathing ring) or `"implicit"` (background scene modulation).
- `source` (optional): `"rule_engine" | "ollama" | "clinician"`.

### 3.3 `session_status` (Session Lifecycle)

```json
{
  "type": "session_status",
  "timestamp": "2026-12-21T05:16:00.000Z",
  "sessionId": "sess-019",
  "payload": {
    "status": "active",
    "patientCode": "PT-014",
    "scene": "Public Speaking Hall",
    "startedAt": "2026-12-21T05:10:00.000Z",
    "vrConnected": true,
    "hardwareConnected": true
  }
}
```

- `status`: `"idle" | "baseline" | "active" | "paused" | "completed" | "aborted"`.

### 3.4 `error` (Non-Fatal Pipeline Warnings)

```json
{
  "type": "error",
  "timestamp": "2026-12-21T05:16:10.000Z",
  "sessionId": "sess-019",
  "payload": {
    "code": "MQTT_TIMEOUT",
    "message": "No ESP32 packet received for 5 seconds",
    "severity": "warning"
  }
}
```

- `severity`: `"warning" | "error"`.
- **Keepalive:** Either WebSocket ping/pong frames or a packet every 1–5s so the dashboard knows the connection is healthy (frontend marks feed stale after `>5s` silence).

---

## 4. REST API Contract (Session History & Metadata)

### `GET /api/health`
Simple readiness probe for connection status checks:
```json
{ "status": "ok", "mqttConnected": true, "ollamaReachable": true }
```

### `GET /api/sessions`
Supports optional query params: `?search=PT-014&status=completed&page=0&size=20`

Returns array (or Spring `Page` — **please confirm** which shape; flat wrapper preferred):
```json
{
  "items": [
    {
      "id": "sess-018",
      "patientCode": "PT-014",
      "startedAt": "2026-12-20T14:00:00.000Z",
      "endedAt": "2026-12-20T14:15:00.000Z",
      "durationSec": 900,
      "scene": "Public Speaking Hall",
      "avgHeartRate": 84.5,
      "peakHeartRate": 112,
      "avgHrv": 38.1,
      "avgSpo2": 98.2,
      "arousalDistribution": { "low": 40, "medium": 45, "high": 15 },
      "adaptationCount": 7,
      "status": "completed"
    }
  ],
  "total": 1
}
```
> **Privacy note:** Use anonymized `patientCode` values (e.g., `PT-014`) rather than PII/full names.

### `GET /api/sessions/{id}`
Returns the session summary above plus:
- `telemetry`: array of `biometric` payload snapshots (with `timestamp`) for replay charts (downsampled to 1–5s intervals for long sessions)
- `adaptations`: array of `adaptation` payload objects (with `timestamp`)

### `GET /api/sessions/active`
Returns the currently active `session_status` payload, or `204 No Content` / `null` when idle.

### Optional Control Endpoints (If In Scope for V1)
- `POST /api/sessions` — start a session (`{ "patientCode": "PT-014", "scene": "Public Speaking Hall" }`)
- `POST /api/sessions/{id}/end` — end/abort session (`{ "status": "completed" | "aborted" }`)
- `POST /api/sessions/{id}/override` — clinician manual calming cue (`{ "action": "breathing_cue" | "reduce_intensity" }`)

### Standard Error Response Format
```json
{
  "timestamp": "2026-12-21T05:16:10.000Z",
  "status": 404,
  "error": "NOT_FOUND",
  "message": "Session sess-999 not found"
}
```

---

## 5. Joint Integration Checklist

- [ ] Backend confirms raw WS vs. STOMP, pagination format, auth, and `hrvRmssdMs` availability
- [ ] Backend publishes a small **sample JSON fixture** (or Swagger/OpenAPI spec at `/swagger-ui.html`) matching real payloads
- [ ] Backend keeps `spo2Percent` strictly as a passive readout (excluded from anxiety/arousal classification and AI prompts)
- [ ] Frontend develops against Mock Mode matching this exact contract (zero blocking)
- [ ] Smoke test together on local network: ESP32/MQTT simulator → Spring Boot → WebSocket → React Dashboard (`VITE_USE_MOCK=false`)
- [ ] Verify edge cases: sensor detached (`sensorConnected: false`), MQTT disconnect, backend restart (frontend auto-reconnect), empty session list
