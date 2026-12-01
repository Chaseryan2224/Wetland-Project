# Wetland-Project
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>NC Constructed Wetland Design Assistant — BIOE 434</title>
  <style>
    :root {
      --bg: #f3f6f4;
      --card: #ffffff;
      --ink: #1b2822;
      --muted: #5e6e66;
      --line: #d6e0da;
      --green: #1f6b49;
      --green-soft: #e7f5ee;
      --amber: #9a5b13;
      --amber-soft: #fff4df;
      --red: #a62626;
      --red-soft: #fdeaea;
      --blue: #1d5d8f;
      --blue-soft: #e8f2fa;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background: var(--bg);
      color: var(--ink);
      line-height: 1.5;
    }

    header {
      background: linear-gradient(135deg, #184a34, #286e4e);
      color: #fff;
      padding: 24px 20px;
      border-bottom: 4px solid #123827;
    }

    .container {
      max-width: 1160px;
      margin: 0 auto;
      padding: 0 18px;
    }

    header h1 {
      margin: 0 0 6px;
      font-size: 26px;
    }

    header p {
      margin: 0;
      opacity: 0.92;
      font-size: 14px;
    }

    .disclaimer-banner {
      background: var(--amber-soft);
      border: 1px solid #ecc988;
      border-left: 5px solid var(--amber);
      color: #4a2d08;
      padding: 12px 16px;
      border-radius: 8px;
      margin: 18px 0;
      font-size: 13.5px;
    }

    .tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 18px;
    }

    .tab-btn {
      background: #e6eee9;
      color: #213a2e;
      border: 1px solid #c7d5cd;
      padding: 10px 15px;
      border-radius: 8px;
      font-weight: 600;
      font-size: 14px;
      cursor: pointer;
    }

    .tab-btn.active {
      background: var(--green);
      color: #fff;
      border-color: var(--green);
    }

    .tab-panel { display: none; }
    .tab-panel.active { display: block; }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 18px;
    }

    .grid-4 {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--line);
      border-radius: 12px;
      padding: 18px;
      margin-bottom: 18px;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.03);
    }

    .card h2 {
      margin: 0 0 12px;
      font-size: 18px;
    }

    .card h3 {
      margin: 14px 0 8px;
      font-size: 15px;
    }

    .map-box {
      position: relative;
      background: #e6efe9;
      border: 1px solid #b9cac0;
      border-radius: 10px;
      height: 250px;
      overflow: hidden;
      margin-bottom: 12px;
    }

    .map-toolbar {
      position: absolute;
      bottom: 10px;
      right: 10px;
      display: flex;
      gap: 8px;
      z-index: 2;
    }

    .btn {
      border: 0;
      border-radius: 8px;
      padding: 8px 13px;
      font-weight: 600;
      font-size: 13px;
      cursor: pointer;
    }

    .btn-amber { background: #c96f16; color: #fff; }
    .btn-green { background: var(--green); color: #fff; }
    .btn-light { background: #eef3f0; color: var(--ink); border: 1px solid #c6d3cb; }

    label {
      display: block;
      font-weight: 600;
      font-size: 13.5px;
      margin: 10px 0 4px;
    }

    input[type="number"], select, input[type="text"] {
      width: 100%;
      padding: 9px 10px;
      border: 1px solid #bcc9c1;
      border-radius: 7px;
      font-size: 14px;
      background: #fff;
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--green);
    }

    .kpi {
      background: #f7faf8;
      border: 1px solid var(--line);
      border-radius: 9px;
      padding: 12px;
      text-align: center;
    }

    .kpi .label {
      font-size: 11.5px;
      text-transform: uppercase;
      color: var(--muted);
      font-weight: 700;
    }

    .kpi .val {
      font-size: 19px;
      font-weight: 700;
      color: var(--green);
      margin-top: 3px;
    }

    .badge {
      display: inline-block;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 700;
    }

    .pass { background: var(--green-soft); color: var(--green); border: 1px solid #b5dec7; }
    .warn { background: var(--amber-soft); color: var(--amber); border: 1px solid #edd095; }
    .fail { background: var(--red-soft); color: var(--red); border: 1px solid #eab7b7; }
    .info { background: var(--blue-soft); color: var(--blue); border: 1px solid #b8d6ee; }

    .zone-bar {
      display: flex;
      height: 30px;
      border-radius: 8px;
      overflow: hidden;
      border: 1px solid #c5d1ca;
      margin: 10px 0 14px;
      font-size: 12px;
      font-weight: 700;
      color: #fff;
    }

    .zone-bar div {
      display: flex;
      align-items: center;
      justify-content: center;
      transition: width 0.2s ease;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13.5px;
    }

    th, td {
      padding: 9px 10px;
      border-bottom: 1px solid var(--line);
      text-align: left;
      vertical-align: top;
    }

    th {
      background: #f1f6f3;
      font-weight: 700;
    }

    .formula-box {
      background: #f5f8f6;
      border: 1px solid var(--line);
      border-radius: 8px;
      padding: 10px 12px;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-size: 13px;
      margin-bottom: 8px;
    }

    @media (max-width: 820px) {
      .grid-2, .grid-4 { grid-template-columns: 1fr; }
    }

    @media print {
      header, .tabs, .map-toolbar, .no-print { display: none !important; }
      .tab-panel { display: block !important; }
      body { background: #fff; }
    }
  </style>
</head>
<body>
  <header>
    <div class="container">
      <h1>NC Constructed Wetland Design Assistant</h1>
      <p>BIOE 434: Ecological Engineering — Preliminary Stormwater Wetland Sizing, NC DEQ MDC Checks &amp; Native Plant Planner</p>
    </div>
  </header>

  <div class="container">
    <div class="disclaimer-banner">
      <strong>Preliminary Planning &amp; Educational Tool:</strong> Estimates use simplified engineering equations and regional North Carolina rainfall lookups. Actual construction requires site surveys, soil borings, seasonal high water table (SHWT) checks, and Licensed Professional Engineer (PE) review.
    </div>

    <div class="tabs no-print">
      <button class="tab-btn active" data-tab="site-hydro">1. Site &amp; Hydrology</button>
      <button class="tab-btn" data-tab="zones-mdc">2. Zones &amp; MDC Checks</button>
      <button class="tab-btn" data-tab="plants">3. Native Plants</button>
      <button class="tab-btn" data-tab="maintenance">4. Maintenance &amp; Equations</button>
      <button class="tab-btn" data-tab="summary">5. Design Summary</button>
    </div>

    <!-- TAB 1: SITE & HYDROLOGY -->
    <section id="site-hydro" class="tab-panel active">
      <div class="grid-2">
        <div class="card">
          <h2>Interactive NC Map &amp; Polygon Sizing</h2>
          <div class="map-box">
            <svg viewBox="0 0 600 250" width="100%" height="100%" aria-label="Simulated NC watershed and wetland map">
              <!-- Topographic contour lines -->
              <path d="M0 45 Q 180 20, 360 55 T 600 40" fill="none" stroke="#c7d6cd" stroke-width="2" />
              <path d="M0 110 Q 200 85, 380 120 T 600 105" fill="none" stroke="#c7d6cd" stroke-width="2" />
              <path d="M0 180 Q 170 155, 370 190 T 600 175" fill="none" stroke="#c7d6cd" stroke-width="2" />
              <!-- Receiving stream -->
              <path d="M475 0 Q 455 120, 495 250" fill="none" stroke="#53a8db" stroke-width="7" />
              <!-- Road -->
              <line x1="25" y1="55" x2="555" y2="175" stroke="#ffffff" stroke-width="8" />
              <line x1="25" y1="55" x2="555" y2="175" stroke="#8f9c95" stroke-width="2" stroke-dasharray="7 6" />
              <!-- Drainage Area Polygon -->
              <polygon id="drainPoly" points="115,35 395,55 425,195 135,215" fill="rgba(217, 119, 6, 0.18)" stroke="#c96f16" stroke-width="3" stroke-dasharray="6 4" />
              <text x="190" y="88" fill="#7c3f06" font-weight="700" font-size="14">Drainage Area (<span id="mapDrainLabel">8.5</span> ac)</text>
              <!-- Proposed Wetland Polygon -->
              <polygon id="wetPoly" points="285,112 405,120 396,178 278,170" fill="rgba(31, 107, 73, 0.25)" stroke="#1f6b49" stroke-width="3" />
              <text x="292" y="150" fill="#144931" font-weight="700" font-size="13">Wetland (<span id="mapWetLabel">0.65</span> ac)</text>
            </svg>
            <div class="map-toolbar">
              <button type="button" class="btn btn-amber" onclick="simulatePolygon('drain')">Draw Drainage</button>
              <button type="button" class="btn btn-green" onclick="simulatePolygon('wet')">Draw Wetland</button>
            </div>
          </div>
          <p style="font-size:12.5px;color:var(--muted);margin:0;">
            Click <strong>Draw Drainage</strong> or <strong>Draw Wetland</strong> to test polygon updates, or enter exact areas below.
          </p>

          <div class="grid-2">
            <div>
              <label for="drainArea">Drainage Area (Acres)</label>
              <input id="drainArea" type="number" step="0.1" min="0" value="8.5" />
            </div>
            <div>
              <label for="wetArea">Available Wetland Area (Acres)</label>
              <input id="wetArea" type="number" step="0.01" min="0" value="0.65" />
            </div>
          </div>
        </div>

        <div class="card">
          <h2>Site Hydrology &amp; Design Storm Inputs</h2>

          <div class="grid-2">
            <div>
              <label for="location">North Carolina Location (NOAA Atlas 14)</label>
              <select id="location">
                <option value="greensboro" selected>Greensboro / Piedmont (Guilford Co.)</option>
                <option value="raleigh">Raleigh / Central NC (Wake Co.)</option>
                <option value="charlotte">Charlotte / Southern Piedmont (Mecklenburg Co.)</option>
                <option value="asheville">Asheville / Mountains (Buncombe Co.)</option>
                <option value="wilmington">Wilmington / Coastal Plain (New Hanover Co.)</option>
              </select>
            </div>
            <div>
              <label for="storm">Design Storm Option</label>
              <select id="storm">
                <option value="wq" selected>Water Quality Storm (1.00 in)</option>
                <option value="1yr">1-Year, 24-Hour Storm</option>
                <option value="2yr">2-Year, 24-Hour Storm</option>
              </select>
            </div>
          </div>

          <label for="impervious">Impervious Area (%): <span id="impVal">60</span>%</label>
          <input id="impervious" type="range" min="0" max="100" step="1" value="60" />

          <label for="soilGroup">Hydrologic Soil Group (HSG)</label>
          <select id="soilGroup">
            <option value="A">Group A (High Infiltration — Sand)</option>
            <option value="B">Group B (Moderate Infiltration — Sandy Loam)</option>
            <option value="C" selected>Group C (Slow Infiltration — Clay Loam)</option>
            <option value="D">Group D (Very Slow Infiltration — Clay)</option>
            <option value="Unknown">Unknown (Field Investigation Needed)</option>
          </select>

          <div class="grid-2">
            <div>
              <label for="pondingIn">Temp Ponding Depth (in): <span id="pondVal">12</span> in</label>
              <input id="pondingIn" type="range" min="4" max="20" step="1" value="12" />
            </div>
            <div>
              <label for="drawdownDays">Target Drawdown Time (Days): <span id="ddVal">3.0</span> d</label>
              <input id="drawdownDays" type="range" min="1" max="7" step="0.5" value="3" />
            </div>
          </div>
        </div>
      </div>

      <div class="card">
        <h2>Calculated Hydrology &amp; Feasibility Results</h2>
        <div id="feasibilityBanner" class="badge pass" style="margin-bottom:12px;">FEASIBLE</div>
        <div class="grid-4">
          <div class="kpi">
            <div class="label">Design Rainfall</div>
            <div class="val" id="outRain">1.00 in</div>
          </div>
          <div class="kpi">
            <div class="label">Runoff Coeff (C)</div>
            <div class="val" id="outC">0.68</div>
          </div>
          <div class="kpi">
            <div class="label">Runoff Volume</div>
            <div class="val" id="outVol">20,981 ft³</div>
          </div>
          <div class="kpi">
            <div class="label">Required Area</div>
            <div class="val" id="outReqAc">0.48 ac</div>
          </div>
        </div>
        <div class="grid-4" style="margin-top:12px;">
          <div class="kpi">
            <div class="label">Available Area</div>
            <div class="val" id="outAvailAc">0.65 ac</div>
          </div>
          <div class="kpi">
            <div class="label">Suggested L × W (3.5:1)</div>
            <div class="val" id="outDims">271 × 77 ft</div>
          </div>
          <div class="kpi">
            <div class="label">Forebay Min Depth</div>
            <div class="val">24–40 in</div>
          </div>
          <div class="kpi">
            <div class="label">Drawdown Target</div>
            <div class="val" id="outDrawdown">3.0 days</div>
          </div>
        </div>
      </div>
    </section>

    <!-- TAB 2: ZONES & MDC CHECKS -->
    <section id="zones-mdc" class="tab-panel">
      <div class="card">
        <h2>Wetland Hydrologic Zone Allocations</h2>
        <p style="font-size:13.5px;color:var(--muted);">
          Adjust zone shares so the total equals <strong>100%</strong> and aligns with NC DEQ Minimum Design Criteria (MDC).
        </p>

        <div class="zone-bar">
          <div id="barForebay" style="width:12%;background:#0284c7;">12%</div>
          <div id="barDeep" style="width:10%;background:#1d4ed8;">10%</div>
          <div id="barShallow" style="width:40%;background:#059669;">40%</div>
          <div id="barTemp" style="width:38%;background:#d97706;">38%</div>
        </div>

        <div id="zoneSumStatus" class="badge pass" style="margin-bottom:12px;">Total Zone Allocation: 100%</div>

        <div class="grid-2">
          <div>
            <label for="pctForebay">Forebay (MDC 6: 10–15%): <span id="lblForebay">12</span>% (<span id="areaForebay">0</span> ft²)</label>
            <input id="pctForebay" type="range" min="0" max="40" value="12" />
          </div>
          <div>
            <label for="pctDeep">Non-Forebay Deep Pools (MDC 7: 5–15%): <span id="lblDeep">10</span>% (<span id="areaDeep">0</span> ft²)</label>
            <input id="pctDeep" type="range" min="0" max="40" value="10" />
          </div>
          <div>
            <label for="pctShallow">Shallow Water Zone (MDC 8: 35–45%): <span id="lblShallow">40</span>% (<span id="areaShallow">0</span> ft²)</label>
            <input id="pctShallow" type="range" min="0" max="70" value="40" />
          </div>
          <div>
            <label for="pctTemp">Temporary Inundation Zone (MDC 9: 30–45%): <span id="lblTemp">38</span>% (<span id="areaTemp">0</span> ft²)</label>
            <input id="pctTemp" type="range" min="0" max="70" value="38" />
          </div>
        </div>
      </div>

      <div class="card">
        <h2>NC DEQ Minimum Design Criteria (MDC) Compliance Audit</h2>
        <table>
          <thead>
            <tr>
              <th>Criterion</th>
              <th>Target Rule</th>
              <th>Current Value</th>
              <th>Status</th>
            </tr>
          </thead>
          <tbody id="mdcTableBody"></tbody>
        </table>
      </div>
    </section>

    <!-- TAB 3: NATIVE PLANTS -->
    <section id="plants" class="tab-panel">
      <div class="card">
        <h2>NC Native Wetland Plant Database &amp; Planting Quantities</h2>
        <div class="grid-4" style="margin-bottom:14px;">
          <div class="kpi">
            <div class="label">Shallow Water Plants</div>
            <div class="val" id="plantShallowCount">0</div>
            <div style="font-size:11.5px;color:var(--muted);">50 / 200 ft² (MDC 13)</div>
          </div>
          <div class="kpi">
            <div class="label">Temp Inundation Plants</div>
            <div class="val" id="plantTempCount">0</div>
            <div style="font-size:11.5px;color:var(--muted);">50 / 200 ft² (MDC 14)</div>
          </div>
          <div class="kpi">
            <div class="label">Embankment Cover</div>
            <div class="val" style="font-size:15px;">Non-Clumping Turf</div>
            <div style="font-size:11.5px;color:var(--muted);">No trees/shrubs (MDC 15)</div>
          </div>
          <div class="kpi">
            <div class="label">Cattails (Typha spp.)</div>
            <div class="val" style="color:var(--red);font-size:15px;">EXCLUDED</div>
            <div style="font-size:11.5px;color:var(--muted);">MDC 16 Invasive Ban</div>
          </div>
        </div>

        <div class="grid-2" style="margin-bottom:12px;">
          <div>
            <label for="plantSearch">Search Plant Name or Function</label>
            <input id="plantSearch" type="text" placeholder="e.g., rush, pickerelweed, nitrogen, buttonbush..." />
          </div>
          <div>
            <label for="zoneFilter">Filter by Hydrologic Zone</label>
            <select id="zoneFilter">
              <option value="ALL">All Approved Zones</option>
              <option value="DEEP">Deep Pool</option>
              <option value="SHALLOW">Shallow Water</option>
              <option value="TEMP">Temporary Inundation</option>
            </select>
          </div>
        </div>

        <table>
          <thead>
            <tr>
              <th>Common Name</th>
              <th>Scientific Name</th>
              <th>Zone</th>
              <th>Growth Form</th>
              <th>Treatment / Ecological Function</th>
              <th>Status</th>
            </tr>
          </thead>
          <tbody id="plantTableBody"></tbody>
        </table>
      </div>
    </section>

    <!-- TAB 4: MAINTENANCE & EQUATIONS -->
    <section id="maintenance" class="tab-panel">
      <div class="grid-2">
        <div class="card">
          <h2>Construction &amp; Maintenance Protocol</h2>
          <ul>
            <li><strong>Erosion &amp; Scour Control:</strong> Stabilize inlets, outlets, and side slopes; use non-clumping turf grass on embankments (no woody trees/shrubs).</li>
            <li><strong>Establishment Care:</strong> Water plants during establishment; avoid unnecessary post-establishment fertilization.</li>
            <li><strong>Routine &amp; Storm Inspections:</strong> Inspect monthly, within 24 hours after storms &gt; 1.0 in, and annually for dam/embankment safety.</li>
            <li><strong>Sediment &amp; Debris Management:</strong> Clean out forebay sediment when depth drops to 15 in; keep outlet trash racks clear.</li>
            <li><strong>Invasive Control &amp; Logging:</strong> Remove invasive plants (such as cattails) early, replant failed areas, and log every inspection.</li>
          </ul>
        </div>

        <div class="card">
          <h2>Transparent Design Equations</h2>
          <div class="formula-box">C = 0.20 + 0.80 × (Impervious % / 100)</div>
          <div class="formula-box">V_runoff (ft³) = Area_drainage (ac) × Rainfall (in) × 3,630 × C</div>
          <div class="formula-box">Area_required (ft²) = max(V_runoff / Ponding_ft, 0.05 × Area_drainage × 43,560)</div>
          <div class="formula-box">Length = sqrt(3.5 × Area_required) ; Width = Area_required / Length</div>
          <div class="formula-box">Plants = ceil(Zone_Area_ft² × 50 / 200)</div>
        </div>
      </div>
    </section>

    <!-- TAB 5: DESIGN SUMMARY -->
    <section id="summary" class="tab-panel">
      <div class="card">
        <h2>Preliminary Design Summary</h2>
        <p id="summaryNarrative"></p>
        <div class="no-print" style="margin-top:14px;">
          <button type="button" class="btn btn-green" onclick="window.print()">Print / Save PDF Summary</button>
        </div>
      </div>
    </section>
  </div>

  <script>
    // Regional NC rainfall depths (inches)
    const RAINFALL_DATA = {
      greensboro: { name: "Greensboro / Piedmont", wq: 1.00, "1yr": 2.88, "2yr": 3.55 },
      raleigh:    { name: "Raleigh / Central NC",  wq: 1.00, "1yr": 3.05, "2yr": 3.72 },
      charlotte:  { name: "Charlotte / Piedmont",  wq: 1.00, "1yr": 3.00, "2yr": 3.68 },
      asheville:  { name: "Asheville / Mountains", wq: 1.00, "1yr": 2.75, "2yr": 3.35 },
      wilmington: { name: "Wilmington / Coastal",  wq: 1.00, "1yr": 3.85, "2yr": 4.70 }
    };

    // Approved native NC wetland plant database (no cattails / Typha)
    const PLANT_DB = [
      { common: "Soft Rush", sci: "Juncus effusus", zone: "SHALLOW", form: "Emergent Herbaceous", fn: "Nutrient uptake & shoreline stabilization" },
      { common: "Pickerelweed", sci: "Pontederia cordata", zone: "SHALLOW", form: "Emergent Herbaceous", fn: "Nitrogen & phosphorus removal, pollinator habitat" },
      { common: "Arrow Arum", sci: "Peltandra virginica", zone: "SHALLOW", form: "Emergent Herbaceous", fn: "Sediment trapping & root bank stability" },
      { common: "Blue Flag Iris", sci: "Iris virginica", zone: "SHALLOW", form: "Emergent Herbaceous", fn: "Nutrient filtration & wildlife cover" },
      { common: "Lizard's Tail", sci: "Saururus cernuus", zone: "SHALLOW", form: "Emergent Herbaceous", fn: "Pollutant sorption & dense root matrix" },
      { common: "Duck Potato / Broadleaf Arrowhead", sci: "Sagittaria latifolia", zone: "SHALLOW", form: "Emergent Herbaceous", fn: "Nutrient uptake & waterfowl forage" },
      { common: "Softstem Bulrush", sci: "Schoenoplectus tabernaemontani", zone: "SHALLOW", form: "Emergent Herbaceous", fn: "Suspended solids & wave damping" },
      { common: "Woolgrass", sci: "Scirpus cyperinus", zone: "SHALLOW", form: "Emergent Herbaceous", fn: "Sediment filtration & habitat structure" },
      { common: "Swamp Milkweed", sci: "Asclepias incarnata", zone: "TEMP", form: "Herbaceous Perennial", fn: "Pollinator support & moist-bank stabilization" },
      { common: "Joe Pye Weed", sci: "Eutrochium fistulosum", zone: "TEMP", form: "Herbaceous Perennial", fn: "Soil anchoring & pollinator nectar" },
      { common: "Cardinal Flower", sci: "Lobelia cardinalis", zone: "TEMP", form: "Herbaceous Perennial", fn: "Riparian bank stability & pollinator habitat" },
      { common: "Scarlet Rose Mallow", sci: "Hibiscus coccineus", zone: "TEMP", form: "Herbaceous Perennial", fn: "Nutrient uptake & wet-edge habitat" },
      { common: "Common Buttonbush", sci: "Cephalanthus occidentalis", zone: "TEMP", form: "Shrub", fn: "Shoreline stabilization & waterfowl cover" },
      { common: "Virginia Sweetspire", sci: "Itea virginica", zone: "TEMP", form: "Shrub", fn: "Erosion control & runoff filtering" },
      { common: "Inkberry", sci: "Ilex glabra", zone: "TEMP", form: "Evergreen Shrub", fn: "Year-round perimeter buffer & cover" },
      { common: "Duckweed", sci: "Lemna minor", zone: "DEEP", form: "Floating Aquatic", fn: "Rapid nutrient uptake & light shading" },
      { common: "Yellow Pond-Lily", sci: "Nuphar lutea ssp. advena", zone: "DEEP", form: "Floating-Leaved Aquatic", fn: "Pool shading & aquatic habitat" },
      { common: "Squarestem Spikerush", sci: "Eleocharis quadrangulata", zone: "DEEP", form: "Emergent / Deep Edge", fn: "Oxygenation & shoreline stabilization" }
    ];

    // Tab switching
    document.querySelectorAll(".tab-btn").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll(".tab-btn").forEach(b => b.classList.remove("active"));
        document.querySelectorAll(".tab-panel").forEach(p => p.classList.remove("active"));
        btn.classList.add("active");
        document.getElementById(btn.dataset.tab).classList.add("active");
      });
    });

    function simulatePolygon(type) {
      if (type === "drain") {
        const nextDrain = (Math.random() * 6 + 4).toFixed(1);
        document.getElementById("drainArea").value = nextDrain;
      } else {
        const nextWet = (Math.random() * 0.6 + 0.25).toFixed(2);
        document.getElementById("wetArea").value = nextWet;
      }
      updateAll();
    }

    function renderPlants() {
      const q = document.getElementById("plantSearch").value.trim().toLowerCase();
      const zone = document.getElementById("zoneFilter").value;
      const tbody = document.getElementById("plantTableBody");
      tbody.innerHTML = "";

      const filtered = PLANT_DB.filter(p => {
        const matchesZone = zone === "ALL" || p.zone === zone;
        const matchesText = !q ||
          p.common.toLowerCase().includes(q) ||
          p.sci.toLowerCase().includes(q) ||
          p.fn.toLowerCase().includes(q);
        return matchesZone && matchesText;
      });

      filtered.forEach(p => {
        const tr = document.createElement("tr");
        tr.innerHTML = `
          <td><strong>${p.common}</strong></td>
          <td><em>${p.sci}</em></td>
          <td><span class="badge info">${p.zone}</span></td>
          <td>${p.form}</td>
          <td>${p.fn}</td>
          <td><span class="badge pass">Approved Native</span></td>
        `;
        tbody.appendChild(tr);
      });
    }

    function updateAll() {
      const drainAc = Math.max(0, parseFloat(document.getElementById("drainArea").value) || 0);
      const availAc = Math.max(0, parseFloat(document.getElementById("wetArea").value) || 0);
      const locKey = document.getElementById("location").value;
      const stormKey = document.getElementById("storm").value;
      const impPct = Math.min(100, Math.max(0, parseFloat(document.getElementById("impervious").value) || 0));
      const soil = document.getElementById("soilGroup").value;
      const pondIn = Math.max(1, parseFloat(document.getElementById("pondingIn").value) || 12);
      const ddDays = Math.max(0.5, parseFloat(document.getElementById("drawdownDays").value) || 3);

      document.getElementById("impVal").textContent = impPct;
      document.getElementById("pondVal").textContent = pondIn;
      document.getElementById("ddVal").textContent = ddDays.toFixed(1);
      document.getElementById("mapDrainLabel").textContent = drainAc.toFixed(1);
      document.getElementById("mapWetLabel").textContent = availAc.toFixed(2);

      const rainIn = RAINFALL_DATA[locKey][stormKey];
      const cVal = 0.20 + 0.80 * (impPct / 100);
      const runoffFt3 = drainAc * rainIn * 3630 * cVal;
      const pondFt = pondIn / 12;
      const storageAreaFt2 = runoffFt3 / pondFt;
      const minFivePctFt2 = drainAc * 0.05 * 43560;
      const reqAreaFt2 = Math.max(storageAreaFt2, minFivePctFt2);
      const reqAreaAc = reqAreaFt2 / 43560;

      const lenFt = reqAreaFt2 > 0 ? Math.sqrt(3.5 * reqAreaFt2) : 0;
      const widFt = lenFt > 0 ? reqAreaFt2 / lenFt : 0;

      document.getElementById("outRain").textContent = `${rainIn.toFixed(2)} in`; document.getElementById("outC").textContent = cVal.toFixed(2); document.getElementById("outVol").textContent = `${Math.round(runoffFt3).toLocaleString()} ft³`;
      document.getElementById("outReqAc").textContent = `${reqAreaAc.toFixed(2)} ac`; document.getElementById("outAvailAc").textContent = `${availAc.toFixed(2)} ac`;
      document.getElementById("outDims").textContent = `${Math.round(lenFt)} ×${Math.round(widFt)} ft`;
      document.getElementById("outDrawdown").textContent = `${ddDays.toFixed(1)} days`;  const fBanner = document.getElementById("feasibilityBanner"); let feasText = "FEASIBLE"; if (reqAreaAc <= 0) { fBanner.className = "badge warn"; fBanner.textContent = "ENTER DRAINAGE AREA"; feasText = "pending valid drainage input"; } else if (availAc >= reqAreaAc) { fBanner.className = "badge pass"; fBanner.textContent = `FEASIBLE (${availAc.toFixed(2)} ac available ≥ ${reqAreaAc.toFixed(2)} ac required)`;
        feasText = "FEASIBLE";
      } else if (availAc >= 0.85 * reqAreaAc) {
        fBanner.className = "badge warn";
        fBanner.textContent = `MARGINAL (${availAc.toFixed(2)} ac available vs.${reqAreaAc.toFixed(2)} ac required)`;
        feasText = "MARGINAL";
      } else {
        fBanner.className = "badge fail";
        fBanner.textContent = `INSUFFICIENT AREA (${availAc.toFixed(2)} ac available vs.${reqAreaAc.toFixed(2)} ac required)`;
        feasText = "INSUFFICIENT AREA";
      }

      // Zones
      const pFore = parseFloat(document.getElementById("pctForebay").value) || 0;
      const pDeep = parseFloat(document.getElementById("pctDeep").value) || 0;
      const pShal = parseFloat(document.getElementById("pctShallow").value) || 0;
      const pTemp = parseFloat(document.getElementById("pctTemp").value) || 0;
      const pSum = pFore + pDeep + pShal + pTemp;

      const areaFore = reqAreaFt2 * (pFore / 100);
      const areaDeep = reqAreaFt2 * (pDeep / 100);
      const areaShal = reqAreaFt2 * (pShal / 100);
      const areaTemp = reqAreaFt2 * (pTemp / 100);

      document.getElementById("lblForebay").textContent = pFore;
      document.getElementById("lblDeep").textContent = pDeep;
      document.getElementById("lblShallow").textContent = pShal;
      document.getElementById("lblTemp").textContent = pTemp;

      document.getElementById("areaForebay").textContent = Math.round(areaFore).toLocaleString();
      document.getElementById("areaDeep").textContent = Math.round(areaDeep).toLocaleString();
      document.getElementById("areaShallow").textContent = Math.round(areaShal).toLocaleString();
      document.getElementById("areaTemp").textContent = Math.round(areaTemp).toLocaleString();

      document.getElementById("barForebay").style.width = `${pFore}\%`; document.getElementById("barForebay").textContent = pFore >= 8 ? `${pFore}%` : "";
      document.getElementById("barDeep").style.width = `${pDeep}\%`; document.getElementById("barDeep").textContent = pDeep >= 8 ? `${pDeep}%` : "";
      document.getElementById("barShallow").style.width = `${pShal}\%`; document.getElementById("barShallow").textContent = pShal >= 8 ? `${pShal}%` : "";
      document.getElementById("barTemp").style.width = `${pTemp}\%`; document.getElementById("barTemp").textContent = pTemp >= 8 ? `${pTemp}%` : "";

      const sumEl = document.getElementById("zoneSumStatus");
      if (pSum === 100) {
        sumEl.className = "badge pass";
        sumEl.textContent = "Total Zone Allocation: 100% (Balanced)";
      } else {
        sumEl.className = "badge fail";
        sumEl.textContent = `Total Zone Allocation: ${pSum}% (Must equal 100%)`;
      }

      // Plant quantities: 50 plants per 200 ft² = 0.25 plants/ft²
      const shalPlants = Math.ceil(areaShal * 0.25);
      const tempPlants = Math.ceil(areaTemp * 0.25);
      document.getElementById("plantShallowCount").textContent = shalPlants.toLocaleString();
      document.getElementById("plantTempCount").textContent = tempPlants.toLocaleString();

      // MDC audit rows
      const checks = [
        {
          name: "MDC 1: Temporary Ponding Depth",
          rule: "≤ 15 in above permanent pool",
          val: `${pondIn} in`, ok: pondIn <= 15 }, { name: "MDC 6: Forebay Share", rule: "10\%–15\% of wetland surface", val: `${pFore}%`,
          ok: pFore >= 10 && pFore <= 15
        },
        {
          name: "MDC 7: Non-Forebay Deep Pools",
          rule: "5%–15% of wetland surface",
          val: `${pDeep}\%`, ok: pDeep >= 5 && pDeep <= 15 }, { name: "MDC 8: Shallow Water Zone", rule: "35\%–45\% of wetland surface", val: `${pShal}%`,
          ok: pShal >= 35 && pShal <= 45
        },
        {
          name: "MDC 9: Temporary Inundation Zone",
          rule: "30%–45% of wetland surface",
          val: `${pTemp}\%`, ok: pTemp >= 30 && pTemp <= 45 }, { name: "MDC 10: Drawdown Time", rule: "2.0–5.0 days", val: `${ddDays.toFixed(1)} days`,
          ok: ddDays >= 2 && ddDays <= 5
        }
      ];

      const mdcBody = document.getElementById("mdcTableBody");
      mdcBody.innerHTML = checks.map(c => `
        <tr>
          <td><strong>${c.name}</strong></td>
          <td>${c.rule}</td>
          <td>${c.val}</td>
          <td><span class="badge ${c.ok ? "pass" : "fail"}">${c.ok ? "PASS" : "CHECK / FAIL"}</span></td>
        </tr>
      `).join("") + `
        <tr>
          <td><strong>Soil &amp; Liner Check</strong></td>
          <td>Flag Group A/B high infiltration</td>
          <td>Soil Group ${soil}</td>
          <td><span class="badge ${(soil === "A" || soil === "B" || soil === "Unknown") ? "warn" : "pass"}">
            ${(soil === "A" || soil === "B") ? "LINER WARNING" : (soil === "Unknown" ? "VERIFY SOIL" : "OK")}
          </span></td>
        </tr>
        <tr>
          <td><strong>Drainage Hydration Check</strong></td>
          <td>≥ 2.0 acres recommended</td>
          <td>${drainAc.toFixed(1)} ac</td>
          <td><span class="badge ${drainAc < 2 ? "warn" : "pass"}">
            ${drainAc < 2 ? "LOW DRAINAGE WARNING" : "OK"}
          </span></td>
        </tr>
      `;

      document.getElementById("summaryNarrative").innerHTML = `
        For a <strong>${drainAc.toFixed(1)}-acre</strong> drainage area in <strong>${RAINFALL_DATA[locKey].name}</strong> with
        <strong>${impPct}\%</strong> impervious cover and a design rainfall of <strong>${rainIn.toFixed(2)} in</strong>, the estimated
        runoff volume is <strong>${Math.round(runoffFt3).toLocaleString()} ft³</strong> (runoff coefficient <em>C</em> = <strong>${cVal.toFixed(2)}</strong>).
        The preliminary required wetland footprint is <strong>${reqAreaAc.toFixed(2)} acres</strong> compared against
        <strong>${availAc.toFixed(2)} acres</strong> available (<strong>${feasText}</strong>), with a suggested flow-path
        footprint of about <strong>${Math.round(lenFt)} ×${Math.round(widFt)} ft</strong>. Recommended native plantings include
        approximately <strong>${shalPlants.toLocaleString()}</strong> shallow-water plants and
        <strong>${tempPlants.toLocaleString()}</strong> temporary-inundation plants, with cattails excluded.
      `;
    }

    document.querySelectorAll("input, select").forEach(el => {
      if (el.id === "plantSearch" || el.id === "zoneFilter") {
        el.addEventListener("input", renderPlants);
        el.addEventListener("change", renderPlants);
      } else {
        el.addEventListener("input", updateAll);
        el.addEventListener("change", updateAll);
      }
    });

    renderPlants();
    updateAll();
  </script>
</body>
</html>
