# Amber Enterprises — Plant Infrastructure & Checklist Web App

An interactive, responsive compliance web application designed strictly for **Panel Room** and **Battery Warehouse** inspections, styled to match the official **Amber Enterprises IT & Facility Infrastructure Compliance Report** PDF layout.

---

## 🎯 Features

1. **Focused on Exactly Two Checklists**:
   * ⚡ **Panel Room Check Sheet** (7 tasks):
     1. `Check panel switches and lugs temp.it should be 30⁰C to 55⁰C`
     2. `Check ABC switch working properly or not`
     3. `Check VMR Voltages on VMR Display`
     4. `Check Surrounding Temperature of panel side It should be 24⁰C to 40⁰C`
     5. `Visually Check all meters and switches`
     6. `Check For Loose Electrical Connections`
     7. `Others`
   * 🔋 **Battery Warehouse Check Sheet** (8 tasks):
     1. `Temp & Humidity sensor. Temp should be between 18⁰C to 25⁰C`
     2. `Fire extinguisher should be at right place`
     3. `Exhaust & Airflow`
     4. `OK/NG Battery Quarantine condition`
     5. `Fireproof Light condition & It should be 6 Nos`
     6. `ESD Grounding`
     7. `Battery condition check above 180 days`
     8. `Others`

2. **Official PDF-Matching Layout**:
   * Header with **Amber Enterprises India Limited**, official Document No. (`03-MAINT40-ALL-F-33` for Panel Room, `03-MAINT40-ALL-F-32` for Battery Warehouse), Version / Date (`00/28-11-2026`), and dynamic date.
   * Section 1: General Inspection Details & Facility Information.
   * Section 2: Real-time Compliance Summary & Audit Score (Total Checks, Verified & Passed %, Issues/NG count, Pending count).
   * Section 3: Itemized Parameter Inspection with interactive **`OK [√]`**, **`NG [╳]`**, **`N/R [∆]`**, and **`Maint [□]`** buttons.

3. **🕒 Change History & Modification Log**:
   * Click **"🕒 Change History"** in the top bar to see a timestamped audit trail of every modification made (item status changes, observations, actions, facility details, prints, and email exports).
   * Filter by document or export the modification log to CSV.

4. **Print, PDF & Email to Senior Colleague**:
   * Integrated **"🖨 Print / Save as PDF"** button (or `Ctrl+P`) with dedicated `@media print` styling that hides controls and yields an exact replica of the Amber compliance PDF.
   * After printing completes (or anytime via **"✉ Email Report"**), an Email dialog opens so you can enter your senior colleague's email, download an attachable filled report snapshot (`.html`), and open your email app (`mailto:`) or Gmail with the pre-filled compliance summary.

---


