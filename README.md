<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>National Dental Booking System — PRD</title>
<style>
  *, *::before, *::after { box-sizing: border-box; }
  body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; font-size: 15px; line-height: 1.7; color: #1a1a1a; background: #fff; margin: 0; padding: 0; }
  .prd-root { max-width: 860px; margin: 0 auto; padding: 2rem 1.5rem; }
  h1 { font-size: 28px; font-weight: 500; margin: 0 0 0.25rem; }
  h2 { font-size: 19px; font-weight: 500; border-bottom: 1px solid #e0e0e0; padding-bottom: 0.4rem; margin: 2.5rem 0 1rem; }
  h3 { font-size: 15px; font-weight: 500; margin: 1.5rem 0 0.5rem; }
  p { margin: 0 0 1rem; }
  ul { margin: 0 0 1rem; padding-left: 1.5rem; }
  li { margin-bottom: 0.4rem; }
  table { width: 100%; border-collapse: collapse; margin: 1rem 0 1.5rem; font-size: 14px; table-layout: fixed; }
  th { background: #f5f5f5; text-align: left; padding: 8px 12px; font-weight: 500; border: 1px solid #e0e0e0; font-size: 13px; color: #555; }
  td { padding: 8px 12px; border: 1px solid #e0e0e0; vertical-align: top; }
  tr:nth-child(even) td { background: #fafafa; }
  .prd-header { background: #E1F5EE; border-radius: 12px; padding: 2rem; margin-bottom: 2rem; }
  .prd-header h1 { color: #0F6E56; }
  .prd-header .subtitle { font-size: 14px; color: #0F6E56; margin: 0 0 1.5rem; }
  .meta-table, .meta-table td, .meta-table tr { border: none !important; background: transparent !important; }
  .meta-table td { padding: 3px 12px 3px 0 !important; font-size: 13px; }
  .meta-table td:first-child { color: #0F6E56; font-weight: 500; min-width: 80px; }
  .primary-outcome { background: #E1F5EE; border-left: 3px solid #1D9E75; border-radius: 0 8px 8px 0; padding: 1rem 1.25rem; margin: 1rem 0 1.5rem; font-size: 14px; color: #0F6E56; }
  .note-box { background: #f5f5f5; border-left: 3px solid #ccc; border-radius: 0 8px 8px 0; padding: 1rem 1.25rem; margin: 1rem 0 1.5rem; font-size: 13px; color: #666; }
  .section-num { color: #1D9E75; font-weight: 500; margin-right: 0.4rem; }
  .phase-badge { display: inline-block; background: #E1F5EE; color: #0F6E56; font-size: 12px; font-weight: 500; padding: 2px 10px; border-radius: 20px; margin-bottom: 0.5rem; }
  .phase-block { border: 1px solid #e0e0e0; border-radius: 8px; padding: 1rem 1.25rem; margin-bottom: 1rem; }
</style>
</head>
<body>
<div class="prd-root">

<div class="prd-header">
  <h1>National Dental Booking System</h1>
  <p class="subtitle">Product Requirements Document — Improving Access to Public Sector Dental Care in Singapore</p>
  <table class="meta-table"><tbody>
    <tr><td>Version</td><td>1.0 — Concept Stage</td></tr>
    <tr><td>Date</td><td>23 February 2026</td></tr>
    <tr><td>Author</td><td>Ann Hui Ching, Medical Officer, SingHealth</td></tr>
  </tbody></table>
</div>

<h2><span class="section-num">1.</span> Executive Summary</h2>
<p>According to the National Oral Health Survey 2019, 90% of Singaporeans suffered some form of gum disease; 57% of participants suffer from moderate to severe periodontitis, which can worsen cardiovascular diseases and diabetes. Yet only 50% of Singaporeans visit a dentist at least once a year, and only 60% of those do so for preventive purposes. 80% of respondents seek care in private clinics, leaving Singapore's public sector dental care structurally underutilised.</p>
<p>Despite a network of polyclinics across healthcare clusters, patients face significant friction when trying to access dental appointments. HealthHub frequently displays no available slots, and the default fallback is calling individual polyclinics at specific times. Cost-related concerns (38.5%) and lack of time (15.2%) were cited as causes for lack of regular dental treatment.</p>
<p>These barriers disproportionately disadvantage lower-income Singaporeans — a higher proportion of Singaporeans aged over 60, of Malay ethnicity, and living in 1–2-room public housing have higher rates of untreated dental caries.</p>
<p>In the move towards Healthier SG, this document proposes a <strong>National Dental Booking System (NDBS)</strong>: a unified, real-time appointment platform that integrates with HealthHub and the scheduling backends of all three clusters.</p>
<div class="primary-outcome"><strong>Primary Outcome:</strong> Increase the number of Singaporeans who regularly access public dental care by removing booking friction, improving slot visibility, and enabling intelligent scheduling, with a focus on socially vulnerable groups.</div>

<h2><span class="section-num">2.</span> Problem Statement</h2>
<h3>2.1 Current Patient Journey</h3>
<ul>
  <li>Navigate to HealthHub and search for dental slots, often finding none displayed.</li>
  <li>Call the polyclinic directly, often at a narrow time window (e.g. 8am at the start of the month) when slots are released — with timing varying across polyclinics.</li>
  <li>If unsuccessful, repeat the process for other polyclinics, without any cross-cluster visibility.</li>
  <li>Drop out of the process entirely — a likely outcome for vulnerable patients with limited time or digital access.</li>
</ul>
<h3>2.2 Root Causes</h3>
<table>
  <thead><tr><th style="width:25%">Root Cause</th><th>Description</th></tr></thead>
  <tbody>
    <tr><td>Stale slot data</td><td>HealthHub does not reflect real-time availability from polyclinic scheduling systems, leading to a persistent "no slots available" display.</td></tr>
    <tr><td>Siloed systems</td><td>Each of the three clusters maintains its own booking backend, with no unified view for patients or coordinators.</td></tr>
    <tr><td>Phone dependency</td><td>Reliance on telephone booking creates inequitable access — disadvantaging those who cannot call at exact release times.</td></tr>
    <tr><td>No intelligent scheduling</td><td>Patients cannot book dental care alongside other preventive health visits, or in coordination with family members.</td></tr>
  </tbody>
</table>
<h3>2.3 Why This Matters: The Clinical Case</h3>
<ul>
  <li>Cardiovascular disease, including infective endocarditis — a life-threatening condition preventable with timely dental care.</li>
  <li>Poorly controlled diabetes, compounded by chronic periodontal infection.</li>
  <li>Nutritional deficiency and reduced quality of life in elderly patients.</li>
</ul>

<h2><span class="section-num">3.</span> Objectives &amp; Success Metrics</h2>
<h3>3.1 Strategic Objectives</h3>
<ul>
  <li>Increase the proportion of Singaporeans who have ever accessed public dental care.</li>
  <li>Increase regularity of dental attendance, particularly for preventive care.</li>
  <li>Improve equity of access for lower-income and digitally vulnerable populations.</li>
  <li>Reduce administrative burden on polyclinic frontline staff from phone booking.</li>
</ul>
<h3>3.2 Key Performance Indicators</h3>
<table>
  <thead><tr><th style="width:22%">Metric</th><th style="width:40%">Definition</th><th>Target</th></tr></thead>
  <tbody>
    <tr><td>Booking conversion rate</td><td>% of users who begin the booking flow and successfully secure an appointment</td><td>&gt;70%</td></tr>
    <tr><td>Slot utilisation rate</td><td>% of available dental slots that are booked vs. left unfilled</td><td>Baseline to establish</td></tr>
    <tr><td>Dropout rate</td><td>% of patients who do not return for a follow-up within 12 months</td><td>Reduce by 20%</td></tr>
    <tr><td>Phone call volume</td><td>Number of inbound booking calls to polyclinics per month</td><td>Reduce by 50%</td></tr>
    <tr><td>Equity index</td><td>Booking rate segmented by income group (via CHAS status)</td><td>Gap to narrow by 30%</td></tr>
    <tr><td>New patient rate</td><td>% of bookings from patients with no prior dental encounter</td><td>Track annually</td></tr>
  </tbody>
</table>

<h2><span class="section-num">4.</span> Project Scope &amp; Phasing</h2>
<div class="phase-block"><div class="phase-badge">Phase 1</div><p><strong>SingHealth Polyclinics</strong> — Web-based booking portal; telephone option retained; basic appointment reminders via SMS/email.</p></div>
<div class="phase-block"><div class="phase-badge">Phase 2</div><p><strong>HealthHub Accuracy Uplift</strong> — Work with Synapxe to ensure HealthHub reflects real-time slot data from the SingHealth integration.</p></div>
<div class="phase-block"><div class="phase-badge">Phase 3</div><p><strong>National Expansion</strong> — Extend to NHG and NUHS polyclinics. Requires cross-cluster governance alignment and MOH-level coordination.</p></div>
<div class="phase-block"><div class="phase-badge">Phase 4</div><p><strong>Intelligent Scheduling &amp; Equity Features</strong> — AI-assisted same-day bundling, EHR-based frequency suggestions, family booking, proximity recommendations, and cancellation notifications.</p></div>
<div class="phase-block"><div class="phase-badge">Phase 5</div><p><strong>CHAS Clinic Expansion</strong> — Explore extension to CHAS-registered private dental clinics.</p></div>

<h2><span class="section-num">5.</span> User Perspectives</h2>
<h3>5.1 Primary Users: Patients</h3>
<ul>
  <li>As a patient, I want to see all available dental slots across polyclinics near me, so I can choose the most convenient time without calling.</li>
  <li>As a lower-income patient, I want to understand which polyclinics accept my CHAS subsidy, so I can book without financial uncertainty.</li>
  <li>As a parent, I want to book dental appointments for myself and my child at the same clinic on the same day, so I do not need to make two separate trips.</li>
  <li>As a working adult, I want to book a dental appointment on the same day as my annual health screening, so I can minimise time off work.</li>
</ul>
<h3>5.2 Secondary Users: Polyclinic Staff</h3>
<ul>
  <li>As a clinic coordinator, I want appointment bookings to flow directly into our scheduling system, so I do not have to manually enter phone bookings.</li>
  <li>As a dental therapist, I want to see my confirmed schedule in real time, so I can plan my sessions effectively.</li>
</ul>

<h2><span class="section-num">6.</span> Functional Requirements</h2>
<h3>6.1 Core Features</h3>
<table>
  <thead><tr><th style="width:28%">Feature</th><th>Requirement</th></tr></thead>
  <tbody>
    <tr><td>Real-time slot display</td><td>Live dental appointment availability from the SingHealth polyclinic scheduling backend. Data must refresh no less than every 5 minutes.</td></tr>
    <tr><td>Search &amp; filter</td><td>Users can filter by polyclinic name, proximity (postcode or MRT), date range, and CHAS acceptance.</td></tr>
    <tr><td>Appointment booking</td><td>Authenticated patients can select and confirm a slot in fewer than 3 steps after authentication.</td></tr>
    <tr><td>SingPass login</td><td>Authentication must use SingPass/MyInfo to pre-fill patient details and confirm identity.</td></tr>
    <tr><td>Confirmation &amp; reminders</td><td>Booking confirmation via SMS and/or email. Automated reminder 48 hours before the appointment.</td></tr>
    <tr><td>Cancellation &amp; rescheduling</td><td>Patients can cancel or reschedule up to 24 hours before their appointment, with freed slots returning to the live pool immediately.</td></tr>
    <tr><td>Telephone fallback</td><td>Telephone booking option retained for patients unable or unwilling to use the digital platform.</td></tr>
  </tbody>
</table>
<h3>6.2 Phase 4 AI Features (Future)</h3>
<ul>
  <li><strong>Bundled scheduling:</strong> Suggest dates where dental and preventive care visits can be combined at the same facility.</li>
  <li><strong>Family booking:</strong> Allow a HealthHub account holder to book for registered family members with linked appointments.</li>
  <li><strong>Proximity recommendation:</strong> Surface clinics within a configurable radius (initially 5 km) with the earliest availability.</li>
</ul>

<h2><span class="section-num">7.</span> Technical Architecture Overview</h2>
<h3>7.1 Integration Architecture</h3>
<table>
  <thead><tr><th style="width:28%">Component</th><th>Description</th></tr></thead>
  <tbody>
    <tr><td>Polyclinic scheduling systems</td><td>Each polyclinic runs iHIS (Integrated Health Information Systems, managed by Synapxe) — the ground truth for slot availability.</td></tr>
    <tr><td>Integration middleware</td><td>A RESTful API layer (or HL7 FHIR-based interface) exposing slot data in a standardised format. GovTech is the likely partner.</td></tr>
    <tr><td>NDBS platform</td><td>A mobile-responsive web application that queries middleware for slot data, handles SingPass authentication, and writes confirmed bookings back to the source system.</td></tr>
    <tr><td>HealthHub sync</td><td>The same middleware feeds slot data to HealthHub, resolving the stale-data problem. Requires a data-sharing agreement with the Synapxe HealthHub team.</td></tr>
  </tbody>
</table>
<h3>7.2 Key Technical Considerations</h3>
<ul>
  <li><strong>Data governance:</strong> Compliance with PDPA and MOH data classification guidelines. Synapxe approval required before patient-identifiable data flows through the integration layer.</li>
  <li><strong>Authentication:</strong> SingPass integration via the NDI platform.</li>
  <li><strong>Hosting:</strong> Government Commercial Cloud (GCC) or equivalent.</li>
  <li><strong>API compatibility:</strong> iHIS API compatibility must be confirmed with Synapxe before development. Fallback options (e.g. file-based batch sync) should be scoped.</li>
  <li><strong>Scalability:</strong> Must handle concurrent load during high-demand periods (e.g. Monday mornings, post-public holiday).</li>
</ul>
<div class="note-box"><strong>Note for developers:</strong> The first step before any development work begins should be a technical discovery session with Synapxe to understand the iHIS API landscape, data formats, and integration constraints. This will determine whether real-time sync is feasible in Phase 1 or whether a polling/batch approach is needed as an interim solution.</div>

<h2><span class="section-num">8.</span> Stakeholder Map</h2>
<table>
  <thead><tr><th style="width:28%">Stakeholder</th><th style="width:35%">Role</th><th>Involvement</th></tr></thead>
  <tbody>
    <tr><td>SingHealth Polyclinics</td><td>Clinical owner; defines slot logic, cancellation policy, subsidy rules</td><td>Lead</td></tr>
    <tr><td>National Dental Centre Singapore</td><td>SingHealth-level partnership</td><td>Collaborator</td></tr>
    <tr><td>GovTech</td><td>Middleware development; platform hosting; SingPass integration</td><td>Build partner</td></tr>
    <tr><td>Synapxe</td><td>iHIS API access; HealthHub data feed; patient data governance</td><td>Enabler / Approver</td></tr>
    <tr><td>MOH / HPB</td><td>Policy alignment; national expansion; dental utilisation data</td><td>Advisor / Future partner</td></tr>
    <tr><td>NHG / NUHS Dental</td><td>Expansion scope in Phase 3</td><td>Future stakeholder</td></tr>
    <tr><td>Polyclinic Admin</td><td>Operational impact; staff training; telephone transition planning</td><td>Impacted party</td></tr>
  </tbody>
</table>

<h2><span class="section-num">9.</span> Risks &amp; Mitigations</h2>
<table>
  <thead><tr><th style="width:25%">Risk</th><th style="width:15%">Impact</th><th>Mitigation</th></tr></thead>
  <tbody>
    <tr><td>iHIS API not available</td><td>High</td><td>Engage Synapxe in discovery phase; scope batch sync fallback.</td></tr>
    <tr><td>Low patient adoption</td><td>Medium</td><td>UX testing with target users; CHAS patient outreach; retain phone option.</td></tr>
    <tr><td>Cross-cluster governance</td><td>Medium</td><td>Build credibility with Phase 1 results; engage MOH as convenor.</td></tr>
    <tr><td>Data privacy concerns</td><td>Medium</td><td>Minimise data collected; clear privacy notice; PDPA compliance.</td></tr>
    <tr><td>Slot gaming / no-shows</td><td>Medium</td><td>Automated reminders; cancellation window policy; waitlist feature.</td></tr>
  </tbody>
</table>

<h2><span class="section-num">10.</span> Assumptions &amp; Out of Scope</h2>
<h3>Assumptions</h3>
<ul>
  <li>SingHealth leadership will sponsor the project and facilitate Synapxe engagement.</li>
  <li>GovTech can be engaged as the development partner.</li>
  <li>iHIS has some form of API or data export capability that can be leveraged for slot data.</li>
  <li>SingPass authentication is acceptable to the target patient population.</li>
</ul>
<h3>Out of Scope for This Document</h3>
<ul>
  <li>Integration with private dental clinics (deferred to Phase 5).</li>
  <li>Changes to dental subsidies, fee structures, or CHAS coverage.</li>
  <li>Clinical record access or integration with patient medical history.</li>
  <li>Mobile application development (web-responsive is sufficient for Phase 1).</li>
</ul>

<h2><span class="section-num">11.</span> Recommended Next Steps</h2>
<table>
  <thead><tr><th style="width:30%">Action</th><th>Detail</th></tr></thead>
  <tbody>
    <tr><td>Secure executive sponsorship</td><td>Present this PRD to SingHealth Group CEO and Group CMB for endorsement and resource commitment.</td></tr>
    <tr><td>Initiate Synapxe discovery</td><td>Arrange a technical discovery session to assess iHIS API capabilities and data-sharing feasibility.</td></tr>
    <tr><td>Engage GovTech</td><td>Submit a request to GovTech's Co-Innovation Programme, proposing NDBS as a whole-of-government digital health initiative.</td></tr>
    <tr><td>Establish baseline data</td><td>Work with SingHealth Dental to collect baseline metrics: call volume, appointment conversion rate, no-show rate, and active patient numbers.</td></tr>
    <tr><td>Define Phase 1 scope</td><td>Agree on polyclinics to be included in the pilot and the timeline for MVP launch.</td></tr>
    <tr><td>Form a working group</td><td>Convene a small cross-functional team: clinical lead, IT/digital lead, operations rep, and a Synapxe liaison.</td></tr>
  </tbody>
</table>

</div>
</body>
</html>
