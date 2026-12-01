# NC Constructed Wetland Design Assistant

**BIOE 434: Ecological Engineering — Fall 2026 Semester Project**  
**North Carolina A&T State University**

An interactive web-based engineering and ecological design tool that helps students, planners, and engineers create preliminary designs for constructed stormwater wetlands in North Carolina. Built in accordance with the **North Carolina Department of Environmental Quality (NC DEQ) Stormwater Design Manual (Chapter 12)**.

---

## 🌐 Live Website
Access the live web application hosted on GitHub Pages:  
**[NC Constructed Wetland Design Assistant (GitHub Pages Link)](#)** *(Replace `#` with your actual GitHub Pages URL once deployed)*

---

## 📋 Features & Capabilities
* **Interactive GIS Site & Polygon Tool:** Outline contributing drainage areas and available wetland footprints on an interactive North Carolina map interface.
* **Location-Based Rainfall Lookup:** Automatically pulls regional NOAA Atlas 14 precipitation estimates (Water Quality Storm, 1-Yr, 2-Yr, 10-Yr, and 25-Yr 24-hour events) across major NC regions (Greensboro, Raleigh, Asheville, Wilmington, and Charlotte).
* **Automated Hydrologic & Sizing Engine:** Computes composite runoff coefficients ($C$), total design storage volumes ($\text{ft}^3$), required wetland surface area (evaluating both volumetric storage and the 5% drainage area rule), and recommended length-to-width flow paths ($3.5:1$ aspect ratio).
* **NC DEQ Minimum Design Criteria (MDC) Audit:** Real-time `PASS`, `WARNING`, and `FAIL` checks against 11 state regulatory criteria—including temporary ponding depth ($\le 15\text{ in}$), bathymetric zone percentages, drawdown time ($2\text{–}5\text{ days}$), and Group A/B soil liner warnings.
* **NC Native Plant Database & Density Calculator:** Filterable database of 22 North Carolina wetland species organized by depth zone. Automatically calculates required plant quantities ($50\text{ plants per } 200\text{ ft}^2$) and programmatically blocks invasive species such as Cattails (*Typha spp.*).
* **Printable Executive Design Summary:** Generates a clean, print-ready engineering summary complete with a cross-sectional elevation profile and maintenance checklist.

---

## 🧮 Engineering Equations & Design Rules

### 1. Composite Runoff Coefficient ($C$)
$$C = 0.20 + 0.80 \times \left(\frac{\text{Impervious \%}}{100}\right)$$

### 2. Design Runoff Volume ($V_{\text{runoff}}$)
$$V_{\text{runoff}} = A_{\text{drainage}} \times P_{\text{design}} \times 3,630 \times C$$
*(Where $A_{\text{drainage}}$ is in acres, $P_{\text{design}}$ is rainfall depth in inches, and $3,630$ converts acre-inches to cubic feet).*

### 3. Required Wetland Footprint ($A_{\text{req}}$)
$$A_{\text{req}} = \max\left(\frac{V_{\text{runoff}}}{d_{\text{ponding}}}, \; 0.05 \times A_{\text{drainage}} \times 43,560\right)$$

### 4. Bathymetric Zone Allocations (NC DEQ MDCs 6–9)
* **Forebay:** $10\%\text{–}15\%$ of surface area ($24"\text{–}40"$ below permanent pool)
* **Non-Forebay Deep Pools:** $5\%\text{–}15\%$ of surface area ($\ge 18"$ below permanent pool)
* **Shallow Water Zone:** $35\%\text{–}45\%$ of surface area ($0"\text{–}9"$ below permanent pool)
* **Temporary Inundation Zone:** $30\%\text{–}45\%$ of surface area ($0"\text{–}15"$ above permanent pool)

---

## 🚀 How to Run & Deploy on GitHub Pages

### Running Locally
1. Clone this repository to your local machine:
   ```bash
   git clone https://github.com/your-username/nc-wetland-design-assistant.git
   ```
2. Navigate to the project directory and install dependencies (if using a Vite/Create-React-App setup) or open the standalone HTML/React build in your browser.

### Deploying to GitHub Pages
1. Push your final code (`index.html`, `nc_wetland_design_assistant.jsx`, and assets) to the `main` branch of your GitHub repository.
2. Go to your repository **Settings** $\rightarrow$ **Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` (or `/docs`), and click **Save**.
4. Wait 1–2 minutes for GitHub to build and publish your live site URL.

---

## 🧪 Validation & Testing
The application was verified against five benchmark test cases before deployment:
1. **TC-01 (Typical NC Site):** Greensboro $8.4\text{-acre}$ commercial site ($62\%$ impervious, Soil Group C) — Verified feasible sizing and cattail exclusion.
2. **TC-02 (Manual Math Check):** $10.0\text{-acre}$ site ($50\%$ impervious, $1.0\text{ in}$ rain) — Confirmed exact match with hand calculations ($V = 21,780\text{ ft}^3$, $A_{\text{req}} = 0.50\text{ ac}$, $2,178\text{ plants}$).
3. **TC-03 (Insufficient Site Test):** Available footprint reduced to $0.20\text{ ac}$ — Confirmed red `INSUFFICIENT AREA` alert banner.
4. **TC-04 (MDC Violation & Soil Check):** Ponding depth set to $18\text{ in}$ & Soil Group A selected — Verified MDC 1 `FAIL` flag and high-infiltration clay liner warning.
5. **TC-05 (Edge Case & Error Handling):** Negative inputs and mismatched zone percentages ($130\%$) — Verified automatic input clamping and sum warning alerts without crashing.

---

## 👥 Team Contributions
* **Hydrology & Engineering Lead:** Formulated Rational runoff equations, volumetric storage sizing rules, aspect ratio ($3.5:1$) geometry, drawdown calculations, and MDC pass/fail audit thresholds.
* **GIS & Site Lead:** Integrated NOAA Atlas 14 rainfall lookup tables across NC regions, developed the interactive GIS polygon drawing interface, and managed spatial area calculations.
* **Ecology & Plant Lead:** Built the 22-species NC native plant database, implemented MDC planting density formulas ($50\text{ plants} / 200\text{ ft}^2$), designed the cross-section diagram, and enforced cattail/invasive exclusion logic.
* **Website & Testing Lead:** Designed the React UI/UX structure, tab navigation, state management, print/export CSS stylesheets, validation test cases, and GitHub Pages deployment.

---

## 📚 References & Data Sources
1. **NC DEQ (2020).** *North Carolina Stormwater Design Manual: Chapter 12 — Stormwater Wetlands*. North Carolina Department of Environmental Quality.
2. **NOAA (2014).** *NOAA Atlas 14, Volume 2, Version 3: Point Precipitation Frequency Estimates for North Carolina*. National Weather Service.
3. **USDA NRCS (2009).** *Small Watershed Hydrology: Technical Release 55 (TR-55)*.
4. **NC State Cooperative Extension & NC Native Plant Society.** *Native Wetland Plants of North Carolina*.

---

> **⚠️ Educational Disclaimer:** *This web application is intended strictly for academic and preliminary planning purposes. It does not produce construction-ready engineering plans. Actual wetland construction requires professional land surveying, geotechnical soil testing, seasonal high water table (SHWT) verification, and certification by a Licensed Professional Engineer (PE).*