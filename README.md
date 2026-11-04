# Amber Enterprises — Plant Infrastructure & Checklist Web App

An interactive, responsive compliance web application designed strictly for **Panel Room** and **Battery Warehouse** inspections, styled to match the official **Amber Enterprises IT & Facility Infrastructure Compliance Report** PDF layout.

---

## 🎯 Features

1. **Focused on Exactly Two Checklists**:
   * ⚡ **Panel Room Check Sheet** (6 exact tasks from Excel Sheet 3):
     1. `Check panel switches and lugs temp.it should be 30⁰C to 55⁰C`
     2. `Check ABC switch working properly or not`
     3. `Check VMR Voltages on VMR Display`
     4. `Check Surrounding Temperature of panel side It should be 24⁰C to 40⁰C`
     5. `Visually Check all meters and switches`
     6. `Check For Loose Electrical Connections`
   * 🔋 **Battery Warehouse Check Sheet** (7 exact tasks from Excel Sheet 4):
     1. `Temp & Humidity sensor. Temp should be between 18⁰C to 25⁰C`
     2. `Fire extinguisher should be at right place`
     3. `Exhaust & Airflow`
     4. `OK/NG Battery Quarantine condition`
     5. `Fireproof Light condition & It should be 6 Nos`
     6. `ESD Grounding`
     7. `Battery condition check above 180 days`

2. **Official PDF-Matching Layout**:
   * Header with **Amber Enterprises India Limited**, Document No., Revision No., and dynamic date.
   * Section 1: General Inspection Details & Facility Information.
   * Section 2: Real-time Compliance Summary & Audit Score (Total Checks, Verified & Passed %, Issues/NG count, Pending count).
   * Section 3: Itemized Parameter Inspection with interactive **`OK [√]`**, **`NG [╳]`**, **`N/R [∆]`**, and **`Maint [□]`** buttons.
   * Section 4: Dual Verification with interactive HTML5 digital signature canvas pads for Inspector and HOD.

3. **📜 Past Records & History Modal**:
   * Click **"📜 Past Records History"** in the top bar to inspect previously completed checklists.
   * Pre-populated with historical records (including the 28-Oct-2026 inspection from the PDF).
   * Click **"View / Load"** to reload any past inspection directly into the official form.
   * Click **"💾 Save Inspection Record"** to save your current submission to the historical record archive.

4. **Print & PDF Generation**:
   * Integrated **"🖨 Print / Save as PDF"** button (or `Ctrl+P`) with dedicated `@media print` styling that hides controls and yields an exact replica of the Amber compliance PDF.

---

## 🚀 How to Run for Your Demo

Simply double-click:
📁 [**`d:\Checklist\index.html`**](file:///d:/Checklist/index.html)

No server or database setup is needed to demonstrate it tomorrow. Everything runs smoothly in Google Chrome or Microsoft Edge.
