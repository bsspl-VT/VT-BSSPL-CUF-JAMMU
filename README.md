<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>BPCL CUF Jammu - Live Staff Pickup & Drop Map</title>
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <style>
    * { box-sizing: border-box; }
    body { font-family: Arial, sans-serif; margin: 0; padding: 0; background: #f4f6f9; color: #222; }
    .header { background: #004b87; color: white; padding: 12px; text-align: center; }
    .controls { display: flex; flex-wrap: wrap; gap: 8px; padding: 10px; background: white; justify-content: center; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
    select, input, button { padding: 8px 10px; font-size: 13px; border-radius: 5px; border: 1px solid #ccc; }
    button { background: #004b87; color: white; border: none; cursor: pointer; font-weight: bold; }
    button:hover { background: #003666; }
    .legend { display: flex; flex-wrap: wrap; gap: 12px; justify-content: center; padding: 8px; background: #eef3f8; font-size: 12px; }
    #etaBox { display: none; background: #e8f4fd; border-left: 5px solid #004b87; padding: 10px 14px; margin: 10px; border-radius: 6px; font-size: 13px; }
    #errorBanner { display: none; background: #f8d7da; border-left: 5px solid #dc3545; color: #842029; padding: 10px 14px; margin: 10px; border-radius: 6px; font-size: 13px; }
    .c-shift-alert { background: #fff3cd; border: 1px solid #ffecb5; color: #664d03; padding: 10px; margin: 10px; border-radius: 6px; display: none; }
    #map { height: 48vh; width: 100%; z-index: 1; }
    .route-panels { display: flex; flex-wrap: wrap; padding: 10px; gap: 15px; }
    .panel { flex: 1; min-width: 310px; background: white; padding: 14px; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
    .panel h3 { margin-top: 0; border-bottom: 2px solid #004b87; padding-bottom: 6px; }
    .stop-card { border: 1px solid #e0e0e0; border-radius: 6px; padding: 8px; margin-bottom: 8px; background: #fafafa; }
    .stop-title { font-weight: bold; margin-bottom: 6px; font-size: 14px; }
    .emp-badge { display: inline-block; padding: 6px 10px; margin: 3px; border-radius: 18px; font-size: 12px; cursor: pointer; user-select: none; transition: transform 0.1s; }
    .emp-badge:active { transform: scale(0.96); }
    .officer-name { font-weight: 800; text-decoration: underline; }
    .staff-name   { font-weight: 400; }
    .status-pending { background-color: #d9534f; color: #fff; }
    .status-picked  { background-color: #ffc107; color: #111; }
    .status-dropped { background-color: #28a745; color: #fff; }
    .common-tag { background: #ff9800; color: black; font-size: 10px; padding: 2px 5px; border-radius: 4px; margin-left: 5px; font-weight: bold; }

    .modal-backdrop { display: none; position: fixed; inset: 0; background: rgba(0,0,0,0.55); z-index: 9999; align-items: center; justify-content: center; padding: 15px; }
    .modal-box { background: white; max-width: 360px; width: 100%; border-radius: 10px; padding: 18px; text-align: center; box-shadow: 0 8px 25px rgba(0,0,0,0.3); }
    .action-btn { width: 100%; padding: 10px; margin: 6px 0; border-radius: 6px; font-size: 14px; font-weight: bold; cursor: pointer; border: none; }
    .btn-pickup { background: #ffc107; color: #111; }
    .btn-drop   { background: #28a745; color: #fff; }
    .btn-reset  { background: #d9534f; color: #fff; }
    .btn-cancel { background: #6c757d; color: #fff; }

    #toastBanner { display: none; position: fixed; bottom: 16px; left: 50%; transform: translateX(-50%); background: #1e293b; color: #fff; padding: 12px 18px; border-radius: 8px; z-index: 10000; font-size: 13px; box-shadow: 0 4px 14px rgba(0,0,0,0.35); max-width: 90%; text-align: center; }
  </style>
</head>
<body>

<div class="header">
  <h2 style="margin:0;">BPCL CUF Jammu - Live Pickup & Drop Tracker</h2>
  <small><b>Bold = Officer</b> | Normal = Staff • Red → Yellow (Pick-up) → Green (Drop)</small>
</div>

<div class="controls">
  <input type="text" id="dateInput" placeholder="Date (e.g. 1-Dec)" style="width:95px;" />
  <select id="shiftSelect">
    <option value="A SHIFT">A SHIFT (Morning)</option>
    <option value="B SHIFT">B SHIFT (Afternoon)</option>
    <option value="C SHIFT">C SHIFT (Night - Next Day Drop)</option>
    <option value="GEN">GEN SHIFT</option>
  </select>
  <select id="roleSelect">
    <option value="VIEWER">Employee / Viewer</option>
    <option value="DRIVER_R1">Driver - Route R1</option>
    <option value="DRIVER_R2">Driver - Route R2</option>
  </select>
  <select id="myNameSelect">
    <option value="">-- Mera Naam (Pop-up & ETA) --</option>
  </select>
  <button type="button" onclick="loadData()">Refresh</button>
</div>

<div class="legend">
  <span>🔴 Red: Not Picked</span>
  <span>🟡 Yellow: Picked Up</span>
  <span>🟢 Green: Dropped</span>
  <span><b>Bold</b>: Officer | Normal: Staff</span>
</div>

<div id="errorBanner"></div>
<div id="etaBox"></div>
<div id="prevNightBanner" class="c-shift-alert"></div>
<div id="map"></div>

<div class="route-panels">
  <div class="panel">
    <h3>🚐 Route R1 Sequence</h3>
    <div id="r1-list">Loading...</div>
  </div>
  <div class="panel">
    <h3>🚐 Route R2 Sequence</h3>
    <div id="r2-list">Loading...</div>
  </div>
</div>

<div id="actionModal" class="modal-backdrop" onclick="if(event.target === this) closeModal()">
  <div class="modal-box">
    <h3 id="modalTitle" style="margin-top:0;">Employee Name</h3>
    <p id="modalSubtitle" style="font-size:13px; color:#555;"></p>
    <button type="button" class="action-btn btn-pickup" onclick="confirmStatus('PICKED')">🟡 Mark PICK-UP (Yellow)</button>
    <button type="button" class="action-btn btn-drop" onclick="confirmStatus('DROPPED')">🟢 Mark DROP at Office (Green)</button>
    <button type="button" class="action-btn btn-reset" onclick="confirmStatus('PENDING')">🔴 Reset to PENDING (Red)</button>
    <button type="button" class="action-btn btn-cancel" onclick="closeModal()">Cancel</button>
  </div>
</div>

<div id="toastBanner"></div>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
  // APNA GOOGLE APPS SCRIPT WEB APP URL YAHAN PASTE KAREIN:
  const SCRIPT_URL = "YOUR_GOOGLE_SCRIPT_URL_HERE";

  const R1_SEQUENCE = [
    "Kunjwani Chok",
    "KUNJAWANI CHOWK - TATA FAIR
