# Smart AI-Powered SOS Detector

**A phone in your pocket can tell the difference between being dropped and being in a crash. This turns that into an automatic emergency alert.**

Built by **Team DataDynamos** during a 24-hour hackathon.

A multi-sensor safety application that detects severe impacts and distress from motion and abnormally loud noise, then pushes an immediate location-pinned alert to Telegram — without the victim needing to touch their phone.

---

## The problem

After a serious road accident, the people most likely to call for help are often the ones least able to. The victim may be unconscious, trapped, or too disoriented to unlock a phone and dial. The first few minutes matter most, and they are frequently the minutes nobody uses.

Manual SOS buttons assume a conscious, capable user. This project removes that assumption.

## How it works

The system watches four independent signals and only raises an alert when **all four** agree. A phone dropped on a desk produces a hard impact but no rotation, no sustained chaos and no change in location — so it is correctly ignored.

| Signal | Threshold | Why it matters |
|---|---|---|
| **Peak impact** | > 18.0 m/s² | Separates a real collision from ordinary handling |
| **Rotation events** | ≥ 2 flips | Counts orientation changes greater than 45° between readings — tumbling, not a single knock |
| **Duration of chaos** | > 1.0 s | A crash is a sustained event; a drop is instantaneous |
| **Distance travelled** | > 15 m | Haversine distance between GPS start and end — the vehicle actually moved |

Only when every condition is met does `analyze_crash_logic` return a confirmed crash. This four-way check is what keeps the false-positive rate low enough for the system to be left running.

Alongside motion, the browser client monitors ambient audio through the Web Audio API and flags abnormally high noise levels, which commonly accompany an impact.

### Alert pipeline

```
report.html                    combined_app.py              Telegram
(sensors in browser)           (Flask backend)              (recipient)

 GPS watchPosition  ──┐
 DeviceMotion        ──┼──POST /report_location──►  crash_analytics
 Microphone/Audio    ──┘                            four-signal check
                                                           │
                                                    confirmed crash
                                                           │
                                                           ▼
                                                 📍 SOS + Google Maps pin
```

The alert message carries the device ID, latitude, longitude, timestamp and a ready-to-tap Google Maps link, so a responder gets a location rather than a description.

## Components

| File | Role |
|---|---|
| `report.html` | Browser client. Reads GPS via `watchPosition`, motion via DeviceMotion, and ambient noise via `getUserMedia` + `AudioContext`. Posts readings to the backend. |
| `combined_app.py` | Flask server on port 5001. Serves the client, maintains the live device registry, and dispatches Telegram alerts. |
| `crash_analytics.py` | The detection logic — impact magnitude, rotation counting, duration and Haversine distance. Pure functions, no I/O. |
| `streamlit_dashboard.py` | Live monitoring dashboard. Plots every active device on a `pydeck` map, red for distress, with an auto-refreshing device table. |

### API

| Route | Method | Purpose |
|---|---|---|
| `/` | GET | Serves the sensor client |
| `/report_location` | POST | Accepts a sensor payload, runs crash analysis, alerts if confirmed |
| `/devices` | GET | Returns all tracked devices and their current state |
| `/health` | GET | Liveness check |

## Tech stack

**Python** · **Flask** · **Streamlit** · **pydeck** · **pandas** · **Telegram Bot API** · **Web Audio API** · **Geolocation API** · **DeviceMotion API**

## Running locally

**1. Install dependencies**

```bash
pip install flask requests python-dotenv streamlit pandas pydeck
```

**2. Configure credentials**

Create a `.env` file in the project root:

```
TELEGRAM_BOT_TOKEN=your_bot_token_here
TELEGRAM_CHAT_ID=your_chat_id_here
```

Get a bot token from [@BotFather](https://t.me/BotFather), and your chat ID from [@userinfobot](https://t.me/userinfobot).

**3. Start the backend**

```bash
python combined_app.py
```

The server listens on port 5001.

**4. Expose it over HTTPS**

Browsers only grant access to GPS, motion sensors and the microphone on a secure origin. For phone testing, tunnel the local server:

```bash
ngrok http 5001
```

Open the resulting HTTPS URL on your phone and grant the permission prompts.

**5. Run the dashboard (optional)**

Set `BACKEND_DEVICES_URL` in `streamlit_dashboard.py` to your backend's `/devices` endpoint, then:

```bash
streamlit run streamlit_dashboard.py
```

## Tuning

The thresholds at the top of `crash_analytics.py` were set for hackathon demo conditions, where a crash has to be simulated by hand. Real deployment would need recalibration against actual crash telemetry — the current values are deliberately reachable so the system can be demonstrated safely.

```python
THRESH_G     = 18.0   # m/s²
THRESH_FLIPS = 2
THRESH_TIME  = 1.0    # seconds
THRESH_DIST  = 15.0   # meters
```

## Limitations

- Device state is held in memory, so it is lost when the backend restarts.
- The backend runs with Flask's development server and `debug=True`; it is not hardened for production.
- CORS is open to all origins to keep tunnelled demo testing simple.
- Detection is tuned for vehicle-style impacts and has not been validated against falls, sports impacts or other distress patterns.
- A single Telegram chat receives all alerts; there is no per-user contact routing.

## Future scope

- Per-user emergency contacts rather than one shared chat
- Persistent storage for device history and post-incident review
- On-device audio classification to distinguish a crash from a car horn or shouting
- Automatic escalation to emergency services when an alert goes unacknowledged
- A cancel window, so a user who is fine can stand the alert down before it is sent

## Team

Built by **Team DataDynamos**.
