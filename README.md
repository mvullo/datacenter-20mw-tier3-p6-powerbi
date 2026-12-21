# Greenfield 20 MW Tier III Data Center — Primavera P6 & Power BI Project Controls

End-to-end CPM schedule modeling, resource and CAPEX cost loading, monthly progress tracking, and executive reporting for a **Greenfield 20 MW Tier III Data Center (`DC-20MW-T3`)**, built in **Oracle Primavera P6 Professional** and connected to **Power BI Desktop**.

![Dashboard Preview](dashboard-preview.png)

## Project Scope & Architecture
- **Facility Type:** Greenfield 20 MW IT Load, Tier III (Concurrently Maintainable, N+1 redundancy)
- **WBS Structure (7 Phases, 35 Activities & 5 Milestones):**
  1. `1.0` Engineering & Permitting
  2. `2.0` Procurement (Long Lead Items: 6x 2.5 MW Diesel Generators, MV/LV Transformers, Switchgear, Modular UPS, Air-Cooled Chillers & CRAH)
  3. `3.0` Civil & Structural (Core & Shell)
  4. `4.0` Electrical Installation (MV/LV)
  5. `5.0` Mechanical & HVAC Installation
  6. `6.0` White Space Architecture & Security
  7. `7.0` Commissioning (Levels 1 to 5: FAT, IVC, Power On, Start-up, FPT N+1, IST 100% Load, RFS)

## Schedule Baseline & Progress Simulation
- **Approved Master Baseline (`BL1`):** Start `01-Feb-2027` → Planned Ready for Service (`COM-070`): `23-Jun-2028`
- **Status Update (`Data Date: 01-Jul-2027`):** Captures engineering completion, civil progress, and a supply-chain manufacturing bottleneck on the diesel generators (`PRO-010`), shifting the projected Ready for Service (`RFS`) date to **`09-Aug-2028`** (**`+47 days`** finish variance) and driving the new Critical Path.
- **Baseline Metrics:**
  - **Total Budget (CAPEX):** `$14,511,500`
  - **Total Labor Hours:** `41,100 hrs` (`ENG-TEAM`, `CIV-CREW`, `MEP-CREW`)
  - **Active Critical Activities:** `8` (`Total Float <= 0`)

## ETL Pipeline & Power BI Data Model
- **Data Cleaning (Power Query):** Removed Primavera P6 dual header rows, stripped unit suffixes (`d` in `Total Float`, `h` in `Planned Units`) and actual date markers (`A`), trimmed `Activity ID` keys, and enforced strict date/numeric data types.
- **Data Model:** Relational model linking `TASK` (`1`) and `TASKRSRC` (`*`) on `Activity ID`, paired with a standalone `Calendario` table (`Jan 2027 – Aug 2028`) for time-phased cumulative calculations.
- **Key DAX Measures & Visuals:**
  - **Executive KPI Cards:** Total Budget (`$14.51M`), Total Labor Hours (`41,100`), Active Critical Activities (`8`), and Finish Variance (`+47 days`).
  - **Cumulative CAPEX S-Curve:** Compares Baseline (`BL1`) vs. Forecast investment curves across the project lifecycle.
  - **Monthly Labor Hours Forecast:** Time-phased workforce demand distribution highlighting peak construction load.
  - **Critical Path & Key Milestones Tracker:** Filtered to `Total Float <= 0`, identifying the exact chain (`PRO-010` → `ELE-020` → `COM-020` to `COM-070`) driving the handover delay, complete with `WBS Code` and `Activity Status` slicers.

