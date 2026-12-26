# My Health Snapshot — SMART on FHIR Patient Application

**HL7 Break the Code credential demonstration**

My Health Snapshot is a patient-facing web application that retrieves **synthetic** health records from the **SMART Health IT R4 sandbox** using SMART on FHIR authorization. The goal is to make available health information easier for patients to review. The project also contains a clearly labeled **fictional Patient Appointment Journey** illustrating how caregivers might eventually follow an imaging appointment.

- **Live app / OAuth return page:** https://vanetrev.github.io/patient-appt-journey/index.html
- **Start patient sign-in:** https://vanetrev.github.io/patient-appt-journey/launch.html
- **Source repository:** https://github.com/vanetrev/patient-appt-journey
- **Health check page:** https://vanetrev.github.io/patient-appt-journey/health.html

> **Demonstration only.** All clinical information is synthetic sandbox data, and the appointment timeline, clinic contact details, staff profiles, and recognition preview are fictional. This is not a production clinical application.

## Launch instructions — start here

**First URL to open:** https://vanetrev.github.io/patient-appt-journey/launch.html

**Sandbox / launcher:** The app uses the **SMART Health IT R4 sandbox** at `launch.smarthealthit.org`. You do **not** need to configure or open a separate SMART Launcher manually: the published `launch.html` page initiates the sandbox authorization itself.

**Launch mode:** **Patient standalone** (not EHR launch). Choose a synthetic patient when the sandbox authorization screen asks you to do so.

**Public configuration (already supplied in the application):**

| Setting | Value / explanation |
| --- | --- |
| Client ID | `my_web_app` (public client ID, not a secret) |
| FHIR server (`iss`) | Constructed automatically by `launch.html` for the SMART Health IT R4 simulation; no manual server URL entry required |
| Redirect URI | `https://vanetrev.github.io/patient-appt-journey/index.html` (the relative `index.html` setting in the code resolves to this published URL) |
| Requested scopes | `launch/patient openid fhirUser patient/Patient.read patient/AllergyIntolerance.read patient/Condition.read patient/MedicationRequest.read patient/Immunization.read patient/Observation.read` |
| Client secret / credentials | No client secret is required for this public sandbox demo; use the sandbox's **synthetic patient authorization flow**, not personal healthcare credentials |

**Launch steps, in order:**

1. Open the **first URL** above in a browser with JavaScript enabled. The page should say **“Starting patient sign-in…”**.
2. The SMART client library automatically redirects you to the SMART Health IT R4 sandbox. Follow its patient standalone sign-in/authorization prompts and select a **synthetic patient**; proceed with authorization if prompted.
3. On success, the browser returns to the published `index.html` page, where the SMART client library completes the authorization-code exchange as needed and requests patient-scoped FHIR resources.
4. **Successful launch:** You should see **My Health Snapshot**, a patient greeting and overview, and dashboard navigation for **Overview, Appointment Journey, Health Records, and Share**. Health Record sections show the information available for your selected synthetic patient; the exact amount of data varies by patient.
5. **Quick functional test:** Click **Health Records** → **BMI Trends** (or **BP Trends**). Locate the **Year** dropdown, select a year offered by the app, and then select a month if available. The graph should show readings for that selection, or a clear message if it has insufficient measurements for a line. Click **View measurement history** to see dated readings grouped by year. The year/month options are populated from the selected synthetic patient's available records, so their exact values will vary.
6. You can also visit **Health Records** → **Medications**, change **Status** from **Active** to **All**, and see all available medication-order records (or the no-records message if that synthetic patient has none).
7. Explore **Appointment Journey** to see fictional example milestones, clinic contact details, a fictional care team, and a recognition preview that does not submit or save anything.
8. Under **Share**, click **Create health link** to create an encrypted SMART Health Link and QR code from available **synthetic** health information. Follow the generated viewer link or scan the QR code in a compatible viewer to see what a recipient can open. This step depends on the availability of the public SHL demo service.

**If launch fails:** Start again from `launch.html` rather than opening `index.html` in a new unauthenticated browser session. Ensure browser JavaScript and the external sandbox authorization page are allowed. The health check at https://vanetrev.github.io/patient-appt-journey/health.html can help distinguish basic hosting availability from an authorization or external-service problem. Sandbox availability, synthetic patient datasets, and the demonstration SHL service are external dependencies.

These instructions describe the GitHub Pages deployment. Local development uses a web server and a matching allowed redirect URI; opening the HTML files directly from disk is not an equivalent SMART launch.

## Requirement 1 — Purpose, users, and improvements

**Intended users:** Patients reviewing their available records. A future caregiver-facing use case is explored through the Appointment Journey concept; caregiver authorization is not implemented.

**Problem:** Clinical information can be difficult to navigate, and caregivers may have limited visibility into the progress of diagnostic imaging appointments.

**What users can do:**
- View patient demographics and available allergies, problems, medication orders, immunizations, laboratory observations, pain assessments, BMI, and blood pressure.
- Filter problems and medications by status and explore historical data in expandable sections.
- Filter BMI and blood pressure charts by **recorded year and month**, using dates present in the sandbox data.
- Review a **fictional** appointment timeline, illustrative clinic contacts and staff profiles; preview a sample recognition message without sending or storing feedback.
- Create an encrypted SMART Health Link with a QR code from an IPS-style summary of available synthetic records.

**Improvements beyond the starter:** Patient-friendly layout and navigation, reformatted measurements/dates, resource tables and status filters, grouped vaccine administrations, collapsible historical records, numeric pain visualization, interactive BMI and blood pressure graphs, pagination for FHIR searches, appointment concept, and SMART Health Link sharing.

## Requirement 2 — FHIR data retrieval and use

**FHIR source:** [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/), accessed only after the patient completes SMART authorization.

The authorized session supplies `client.patient.id`; `loadSummary(client)` in [index.html](index.html) uses that patient identifier for related searches. `client.patient.read()` retrieves the `Patient` resource. `search(client, type, patientId)` issues requests such as `Observation?patient=<authorized-patient-id>&_count=100` through `client.request()`, verifies FHIR `Bundle` responses, extracts `entry[].resource`, and follows available pagination links (up to ten pages). `Promise.all()` initiates the resource requests concurrently and `showSummary()` renders the resulting information.

| FHIR resource | Example authorized request | How the response is used |
| --- | --- | --- |
| `Patient` | `GET Patient/{patientId}` through `client.patient.read()` | Name, gender, date of birth, age |
| `Condition` | `GET Condition?patient={patientId}&_count=100` | Problems, clinical status, onset/recorded dates |
| `AllergyIntolerance` | `GET AllergyIntolerance?patient={patientId}&_count=100` | Available allergy records; an empty search does **not** establish no known allergies |
| `MedicationRequest` | `GET MedicationRequest?patient={patientId}&_count=100` | Medication orders, ordered dates, recorded order status |
| `Immunization` | `GET Immunization?patient={patientId}&_count=100` | Vaccine administrations grouped by matching coding and expandable dates |
| `Observation` | `GET Observation?patient={patientId}&_count=100` | Height, weight, laboratory values, pain scores, BMI and blood pressure history |

`{patientId}` is supplied by the authorized SMART session, not typed by the reviewer. These examples reflect the actual `search()` request pattern. FHIR data is linked through the selected patient context, and observation records are further interpreted according to their codes and dates.

The appointment milestones and staff recognition concept are **not** retrieved from the FHIR server.

## Requirement 3 — SMART authorization workflow and settings

[launch.html](launch.html) configures a **patient standalone launch**, not an EHR launch. The patient starts at `launch.html`, and the synthetic patient context is selected during sandbox authorization.

**SMART SDK:** The app loads the browser bundle of **`fhirclient@3.0.1`** (SMART JavaScript client) from jsDelivr in both `launch.html` and `index.html`. Rather than implementing OAuth redirects and token requests manually, it calls `FHIR.oauth2.authorize()` and `FHIR.oauth2.ready()`. The library implements the browser-based SMART authorization-code flow, including its supported PKCE handling, state management, token exchange, and authorized FHIR request handling. `launch.html` supplies the public configuration; the library handles the protocol details. The application does **not** store a client secret in the source.

| Mandatory component | Implementation |
| --- | --- |
| Launch type | Patient standalone; `launch.html` constructs simulation options for the sandbox rather than receiving EHR launch context |
| FHIR server (`iss`) | `sandboxIss` is built from the SMART Health IT R4 simulation FHIR base URL. The SMART client library uses server metadata for SMART authorization/token endpoint discovery |
| Client ID | `my_web_app` identifies this public app; a client ID is **not** a client secret or access token |
| Scopes | `launch/patient` requests patient context; `openid` and `fhirUser` request identity information; `patient/Patient.read`, `patient/AllergyIntolerance.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/Immunization.read`, `patient/Observation.read` request patient-scoped read access. Granted scopes may differ from requested scopes |
| Redirect URI | `index.html`, resolved against the hosted application URL; it must match the URI permitted by the authorization server |
| Start authorization | `FHIR.oauth2.authorize()` in `launch.html` starts the authorization-code flow and redirects the browser to the authorization server |
| Complete authorization | `FHIR.oauth2.ready()` in `index.html` handles the return, completes the code/token exchange when needed, and provides an authorized FHIR client for subsequent requests |

**Flow:** Open standalone launch → redirect to sandbox authorization → choose/authorize synthetic patient → return to `index.html` with authorization code → SMART library exchanges code for access token → authorized patient-scoped FHIR requests. The app does not directly expose tokens as a dashboard feature.

## Requirement 4 — Understandable presentation and missing information

The UI uses grouped sections, filters, human-readable labels, formatted dates, familiar measurement units where applicable, and graphs based on **dated FHIR observations**, not fabricated values. Time filters list years/months represented by retrieved data. Raw clinical record values are not changed by display conversions.

Where information is absent, the interface indicates that records or reference ranges are unavailable rather than inventing findings. A status filter can also show **“No matching records”** when available records exist but none meet the selected status. An unavailable or insufficient dated BMI/BP series is explained instead of plotted with invented readings. A FHIR retrieval or authorization failure is surfaced as an error rather than silently treated as a confirmed negative clinical finding. **No allergy records returned is not equivalent to a confirmed “no known allergies.”** Lab reference ranges are displayed only when supplied by the record, and an out-of-range value is not itself a diagnosis. Some results, histories, or resources may be incomplete.

## Requirement 5 — Responsible development and limitations

- Only **synthetic sandbox records** are used. The project does not process real patient data.
- This GitHub Pages app uses a **public client**; no OAuth client secret is embedded in public code. Client IDs are public identifiers, not passwords.
- Passwords, client secrets, access tokens, authorization codes, and private sharing links/decryption keys should not be committed to repositories, pasted into screenshots, or included in submitted recordings.
- The SMART client library handles the token flow, but this teaching/demo app has **not** completed production security, privacy, access-control, reliability, or clinical validation review.
- Missing or incomplete sandbox records limit what the dashboard can show. FHIR search pagination is capped at ten pages.
- Appointment Journey, example clinic phone/address details, fictional staff profiles, and recognition previews are **not connected to scheduling, EHR workflows, or a feedback backend**. No recognition messages are transmitted or persisted.
- Caregiver identity, consent, delegation and proxy access are not implemented.

## Requirement 6 — Kill the Clipboard (applicable)

The app is patient-facing and includes a **SMART Health Link** demonstration.

1. `ipsBundle()` in `index.html` assembles available synthetic patient information into an **IPS-style FHIR document Bundle**. This is assembled client-side because this sandbox does not support `Patient/$summary`; it is not a claim of formal IPS conformance.
2. `createHealthLink()` encrypts the assembled summary and uploads the **encrypted** payload to a **public demonstration sharing service** at `api.vaxx.link`.
3. `drawQr()` creates a QR code for the sharing link.
4. A recipient can follow the link in a compatible [SMART Health Link viewer](https://viewer.tcpdev.org/) to retrieve/decrypt the shared synthetic summary. The link includes sensitive key material and should only be used here with synthetic data.

This illustrates how reusable, structured information could reduce repeated patient form entry, but **the application does not implement intake/import into a receiving healthcare organization's systems**. The QR code is not direct access to the original FHIR server or EHR.

## Project files

| File | Purpose |
| --- | --- |
| [launch.html](launch.html) | Standalone SMART OAuth launch and requested scopes |
| [index.html](index.html) | OAuth callback, FHIR requests and rendering, appointment concept, encrypted SMART Health Link/QR code |
| [health.html](health.html) | Static hosting check |
| [.nojekyll](.nojekyll) | Allows GitHub Pages to serve project files as-is |
| README.md | Project overview, requirements mapping, setup and limitations |

## References

- [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [HL7 FHIR R4](https://hl7.org/fhir/R4/)
- [HL7 International Patient Summary](https://hl7.org/fhir/uv/ips/)
- [SMART Health Links specification](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html)
- [CMS Kill the Clipboard initiative](https://www.cms.gov/health-tech-ecosystem/early-adopters/kill-the-clipboard)
