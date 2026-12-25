# Dellivery NDR Rescue — local demo application

This is a Java Spring Boot application built around the supplied India AI Open pilot pack.

## What is included
- 2,000 NDR events loaded from the supplied `ndr_events.jsonl`.
- 300 sample customer conversations retained in `sample_conversations.jsonl`.
- Dashboard metrics and NDR reason breakdown.
- Search/filterable case queue.
- Local demo case-status updates.
- A rule-based multilingual-ready conversation copilot with safe handling for STOP, address issues, COD/prepaid interest, reattempt requests and "never ordered" messages.
- Responsive browser UI.

## Important scope and safety notes
This build is a **local demonstration**, not a production WhatsApp or TMS integration. It does not send messages, call the TMS sandbox, validate serviceable pincodes, create payment links, or perform real opt-outs. The assistant is rule-based, not a connected generative AI model. Demo status changes are stored in memory and reset when the app restarts. Customer details are read locally from the provided dataset; do not expose this demo publicly with real personal data.

The client brief requires: contact within 30 minutes; no more than one reminder; no Sunday reattempts; reattempts within today to 3 days; complete address (house/flat, landmark, pincode) and TMS pincode validation; idempotency keys on writes; 30 requests/minute; retry with backoff; STOP opt-out; no discounts/refunds/free delivery; human handoff. These require the real TMS API and messaging-provider integration before production.

## Requirements
- JDK 17 or later (you have Java 26 installed).
- Internet connection on first run so Maven can download dependencies.
- IntelliJ IDEA Community Edition.

## Run in IntelliJ
1. Extract this ZIP to a normal folder, e.g. `C:\Projects\dellivery-ndr-rescue`.
2. In IntelliJ choose **File → Open**, select the extracted `dellivery-ndr-rescue` folder (the one containing `pom.xml`), and open it as a project.
3. If IntelliJ asks to trust the project, choose **Trust Project**.
4. If it asks to load Maven changes, choose **Load** / **Import Maven Project**. IntelliJ can use its bundled Maven; a separate Maven install is not required.
5. Wait until dependencies finish downloading.
6. Open `src/main/java/com/dellivery/rescue/RescueApplication.java`.
7. Click the green run triangle next to `main`, or right-click the file and choose **Run 'RescueApplication'**.
8. Open `http://localhost:8080` in Chrome.

## If IntelliJ does not import Maven
Open the Maven tool window and click **Reload All Maven Projects**. Ensure Project SDK points to your installed JDK.

## Build from terminal (optional)
From the project folder:
```bash
mvn spring-boot:run
```

## API endpoints
- `GET /api/health`
- `GET /api/metrics`
- `GET /api/ndr?q=&reason=&status=&limit=`
- `GET /api/recent`
- `POST /api/cases/{ndrId}/resolve` with JSON `{"status":"RESCUED","action":"Reattempt requested"}`
- `POST /api/assistant` with JSON `{"message":"Please deliver tomorrow evening"}`

## Evaluation notes
The dashboard uses the complete NDR event feed. It initially displays the first 100 matching rows; search and reason filter query the full in-memory dataset. Metrics count the full 2,000 events. The sample conversations are included as the evaluation reference pack but are not yet wired into an automated scoring harness.
