# ReportSaral
ReportSaral — Family Health & AI Report Companion

Your Health. Your Reports. Your Care.

An AI-powered personal and family health web application built for Indian households, supporting English, हिंदी (Hindi), and मराठी (Marathi), age-tailored family care, and clinical safety guardrails.

Key Features

Authentication & Guest Mode: Sign in with Google, authenticate with Email & Password, or jump straight into Guest Mode with local persistence and optional real-time cloud sync when Firebase is configured.

Multi-Member Family Vault: Create, edit, and switch between profiles for Self, Mother, Father, Wife/Spouse, Son, and Daughter, each maintaining its own reports, vitals, medications, appointments, and emergency medical ID.

Age & Relationship Care Engine: Dynamically tailors preventive checklists, screening guidance, and AI assistant context based on each member's age and relationship (pediatric growth & immunization, women's wellness, adult metabolic care, or 50+ senior heart/bone/kidney care).

Fact-Separated AI Report Analyzer:

Accepts PDF, JPG, JPEG, and PNG medical reports.

Separates Verified Laboratory Facts (calculated deterministically against lab reference ranges) from Plain-Language AI Explanations.

Includes Verify / Edit Values mode with live recalculation across English, Hindi, and Marathi, plus Voice Read-Aloud (speechSynthesis) and print/export support.

Vitals & Longitudinal Trends: Interactive Chart.js graphs for Blood Glucose, Hemoglobin, Blood Pressure, Weight & BMI, and Heart Rate, plus marker comparisons over time.

Medication Adherence Tracker: Daily dose checklists (Taken / Skipped), adherence progress bar, pause/resume controls, and dose history logs.

Verified Doctors, Consent Sharing & India 112 Emergency: Specialist slot booking with double-booking prevention, time-bound report sharing (24 Hours, 7 Days, 30 Days) with instant revocation and an access audit log, plus a 112 / 108 / 181 / 14567 / 14416 emergency hub with a permission-only GPS location link generator.

Tech Stack

Frontend: HTML5, Tailwind CSS, Lucide Icons, Chart.js

Languages & Voice: Custom EN / HI / MR localization engine + Web Speech API (speechSynthesis)

AI & Cloud (Optional): Gemini API (generateContent with structured JSON schema) + Firebase Auth & Cloud Firestore with localStorage fallback and portable Sync Codes

Running Locally

Clone or download the repository files.

Open index.html directly in any modern desktop or mobile browser (or serve it with a local static server such as npx serve or VS Code Live Server).

Choose Continue with Google, Email Sign In / Sign Up, or Continue as Guest to start managing family profiles and analyzing reports.

Clinical Safety & Privacy Notice

Informational Only: ReportSaral does not provide medical diagnoses, clinical triage, or prescription/dosage changes. Always consult a qualified healthcare professional for medical decisions.

Emergency Escalation: For acute or life-threatening symptoms (such as chest pain, severe breathlessness, fainting, or heavy bleeding), call 112 or 108 immediately.
