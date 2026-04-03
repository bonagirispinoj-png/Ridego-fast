<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>RideGo — Smart Rides</title>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<style>
:root {
  --primary: #FF6B35;
  --primary-dark: #e55a25;
  --secondary: #1A1A2E;
  --accent: #16213E;
  --green: #00C853;
  --green-dark: #00A344;
  --red: #FF3D57;
  --yellow: #FFD600;
  --purple: #7C4DFF;
  --blue: #2196F3;
  --bg: #F5F5F5;
  --card: #ffffff;
  --text: #1A1A2E;
  --muted: #888;
  --border: #E8E8E8;
  --shadow: 0 4px 20px rgba(0,0,0,0.08);
}
* { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
body { font-family: 'Nunito', sans-serif; background: var(--bg); color: var(--text); min-height: 100vh; overflow-x: hidden; }
.screen { display: none; }
.screen.active { display: block; }

.app-header { background: var(--secondary); color: #fff; padding: 14px 16px; display: flex; align-items: center; justify-content: space-between; position: sticky; top: 0; z-index: 100; }
.header-sub { font-size: 11px; opacity: 0.6; font-weight: 400; }
.card { background: var(--card); border-radius: 16px; padding: 16px; margin: 10px; box-shadow: var(--shadow); }
.card-title { font-size: 16px; font-weight: 800; margin-bottom: 12px; }

input, select, textarea {
  display: block; width: 100%; padding: 13px 14px; margin: 6px 0 12px;
  border: 1.5px solid var(--border); border-radius: 12px; font-size: 15px;
  font-family: 'Nunito', sans-serif; background: #fff; color: var(--text); transition: border-color 0.2s;
}
input:focus, select:focus, textarea:focus { outline: none; border-color: var(--primary); }
label { font-size: 13px; font-weight: 700; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; display: block; margin-bottom: 2px; }
textarea { resize: vertical; min-height: 70px; }

.btn {
  display: block; width: 100%; padding: 14px; margin: 6px 0;
  border: none; border-radius: 12px; font-size: 15px; font-weight: 800;
  cursor: pointer; font-family: 'Nunito', sans-serif; transition: all 0.2s; text-align: center;
}
.btn:active { transform: scale(0.97); }
.btn-primary { background: var(--primary); color: #fff; }
.btn-secondary { background: var(--secondary); color: #fff; }
.btn-green { background: var(--green); color: #fff; }
.btn-red { background: var(--red); color: #fff; }
.btn-gray { background: #E8E8E8; color: var(--text); }
.btn-outline { background: transparent; border: 2px solid var(--primary); color: var(--primary); }
.btn-sm { padding: 8px 14px; font-size: 13px; margin: 4px; width: auto; display: inline-block; border-radius: 8px; }
.btn-purple { background: var(--purple); color: #fff; }
.btn-blue { background: var(--blue); color: #fff; }

#screen-landing { min-height: 100vh; background: linear-gradient(160deg, var(--secondary) 0%, var(--accent) 60%, #0F3460 100%); }
.landing-hero { padding: 50px 20px 30px; text-align: center; }
.landing-hero .logo { font-size: 42px; font-weight: 900; color: #fff; letter-spacing: -1px; }
.landing-hero .logo span { color: var(--primary); }
.landing-hero .tagline { color: rgba(255,255,255,0.65); font-size: 15px; margin-top: 8px; }
.landing-hero .hero-icon { font-size: 72px; margin: 20px 0; animation: float 3s ease-in-out infinite; }
@keyframes float { 0%,100% { transform: translateY(0); } 50% { transform: translateY(-10px); } }
.landing-cards { padding: 0 16px 30px; }
.role-card { background: rgba(255,255,255,0.08); backdrop-filter: blur(10px); border: 1px solid rgba(255,255,255,0.15); border-radius: 20px; padding: 20px; margin: 12px 0; cursor: pointer; transition: all 0.2s; display: flex; align-items: center; gap: 16px; }
.role-card:active { transform: scale(0.97); background: rgba(255,255,255,0.15); }
.role-card .role-icon { font-size: 36px; }
.role-card .role-info h3 { color: #fff; font-size: 17px; font-weight: 800; }
.role-card .role-info p { color: rgba(255,255,255,0.55); font-size: 13px; margin-top: 2px; }
.role-card .arrow { margin-left: auto; color: rgba(255,255,255,0.4); font-size: 20px; }

.map-container { height: 240px; border-radius: 14px; overflow: hidden; margin: 10px; background: #e0e0e0; position: relative; }
.map-container .leaflet-container { border-radius: 14px; }
.map-pin { position: absolute; top: 50%; left: 50%; transform: translate(-50%,-100%); font-size: 28px; pointer-events: none; z-index: 500; }
.locate-btn { position: absolute; bottom: 10px; right: 10px; background: white; border: none; border-radius: 50%; width: 40px; height: 40px; font-size: 18px; cursor: pointer; box-shadow: 0 2px 8px rgba(0,0,0,0.2); z-index: 500; }

.vehicle-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin: 10px 0; }
.vehicle-option { background: #f8f8f8; border: 2px solid transparent; border-radius: 12px; padding: 12px 6px; text-align: center; cursor: pointer; transition: all 0.2s; }
.vehicle-option.selected { border-color: var(--primary); background: #fff3ee; }
.vehicle-option .v-icon { font-size: 26px; display: block; }
.vehicle-option .v-name { font-size: 12px; font-weight: 700; margin-top: 4px; }
.vehicle-option .v-price { font-size: 11px; color: var(--muted); }

.fare-box { background: linear-gradient(135deg, #fff3ee, #ffe8dc); border: 1.5px solid #ffcdb5; border-radius: 14px; padding: 14px; margin: 8px 0; }
.fare-box .fare-amount { font-size: 28px; font-weight: 900; color: var(--primary); }
.fare-box .fare-label { font-size: 13px; color: var(--muted); }

.ride-tracking { text-align: center; padding: 20px 10px; }
.tracking-steps { display: flex; flex-direction: column; gap: 0; margin: 20px 10px; }
.tracking-step { display: flex; align-items: flex-start; gap: 14px; padding: 12px 0; position: relative; }
.tracking-step:not(:last-child)::after { content: ''; position: absolute; left: 15px; top: 50px; width: 2px; height: calc(100% - 20px); background: var(--border); }
.step-dot { width: 32px; height: 32px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 15px; flex-shrink: 0; }
.step-dot.done { background: var(--green); }
.step-dot.active { background: var(--primary); animation: pulse 1.5s infinite; }
.step-dot.pending { background: var(--border); }
@keyframes pulse { 0%,100% { box-shadow: 0 0 0 0 rgba(255,107,53,0.4); } 50% { box-shadow: 0 0 0 8px rgba(255,107,53,0); } }
.step-info h4 { font-size: 15px; font-weight: 700; }
.step-info p { font-size: 13px; color: var(--muted); margin-top: 2px; }

.driver-info-card { background: var(--secondary); color: #fff; border-radius: 20px; padding: 16px; margin: 10px; }
.driver-info-card .d-name { font-size: 18px; font-weight: 800; }
.driver-info-card .d-detail { font-size: 13px; opacity: 0.7; margin-top: 2px; }
.driver-info-card .d-rating { color: var(--yellow); font-size: 13px; margin-top: 4px; }
.driver-avatar { width: 56px; height: 56px; border-radius: 50%; background: rgba(255,255,255,0.15); font-size: 28px; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
.contact-row { display: flex; gap: 8px; margin-top: 12px; }
.contact-btn { flex: 1; background: rgba(255,255,255,0.12); border: none; color: #fff; border-radius: 10px; padding: 10px; font-size: 13px; font-weight: 700; font-family: 'Nunito', sans-serif; cursor: pointer; }

.badge { display: inline-block; padding: 4px 10px; border-radius: 20px; font-size: 12px; font-weight: 800; }
.badge-pending { background: #FFF3E0; color: #E65100; }
.badge-accepted { background: #E3F2FD; color: #1565C0; }
.badge-completed { background: #E8F5E9; color: #1B5E20; }
.badge-cancelled { background: #FFEBEE; color: #B71C1C; }
.badge-approved { background: #E8F5E9; color: #1B5E20; }
.badge-rejected { background: #FFEBEE; color: #B71C1C; }
.badge-review { background: #EDE7F6; color: #4A148C; }
.badge-online { background: #E8F5E9; color: #1B5E20; }
.badge-trial { background: #E3F2FD; color: #1565C0; }

.tabs { display: flex; gap: 6px; padding: 10px 10px 0; overflow-x: auto; }
.tabs::-webkit-scrollbar { display: none; }
.tab-btn { padding: 8px 16px; border-radius: 20px; border: none; font-size: 13px; font-weight: 700; font-family: 'Nunito', sans-serif; cursor: pointer; white-space: nowrap; transition: all 0.2s; background: #E8E8E8; color: var(--text); }
.tab-btn.active { background: var(--primary); color: #fff; }

.ride-card { background: #fff; border-radius: 14px; padding: 14px; margin: 8px 10px; box-shadow: var(--shadow); border-left: 4px solid var(--border); }
.ride-card.pending { border-left-color: var(--yellow); }
.ride-card.accepted { border-left-color: var(--primary); }
.ride-card.completed { border-left-color: var(--green); }
.ride-card.cancelled { border-left-color: var(--red); }
.ride-card h4 { font-size: 15px; font-weight: 800; margin-bottom: 6px; }
.ride-card p { font-size: 13px; color: var(--muted); margin: 2px 0; }
.ride-card .fare { font-size: 20px; font-weight: 900; color: var(--primary); }
.route-line { display: flex; flex-direction: column; gap: 4px; background: #f8f8f8; border-radius: 10px; padding: 10px 12px; margin: 8px 0; }
.route-line .pickup { font-size: 13px; font-weight: 700; color: var(--green-dark); }
.route-line .drop { font-size: 13px; font-weight: 700; color: var(--red); }

.duty-toggle { background: var(--secondary); border-radius: 16px; padding: 16px; margin: 10px; display: flex; align-items: center; justify-content: space-between; }
.duty-toggle .toggle-info h3 { color: #fff; font-size: 16px; font-weight: 800; }
.duty-toggle .toggle-info p { color: rgba(255,255,255,0.5); font-size: 12px; }
.toggle-switch { position: relative; width: 56px; height: 28px; }
.toggle-switch input { opacity: 0; width: 0; height: 0; }
.toggle-slider { position: absolute; top: 0; left: 0; right: 0; bottom: 0; background: #555; border-radius: 28px; transition: 0.3s; cursor: pointer; }
.toggle-slider:before { position: absolute; content: ''; width: 22px; height: 22px; top: 3px; left: 3px; background: white; border-radius: 50%; transition: 0.3s; }
input:checked + .toggle-slider { background: var(--green); }
input:checked + .toggle-slider:before { transform: translateX(28px); }

.earnings-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin: 10px; }
.earnings-item { background: #fff; border-radius: 14px; padding: 14px; box-shadow: var(--shadow); text-align: center; }
.earnings-item .amount { font-size: 22px; font-weight: 900; color: var(--primary); }
.earnings-item .label { font-size: 12px; color: var(--muted); font-weight: 600; }

.admin-stat-grid { display: grid; grid-template-columns: repeat(2,1fr); gap: 10px; margin: 10px; }
.stat-card { background: var(--card); border-radius: 14px; padding: 16px; box-shadow: var(--shadow); text-align: center; }
.stat-card .stat-num { font-size: 28px; font-weight: 900; color: var(--primary); }
.stat-card .stat-label { font-size: 12px; color: var(--muted); font-weight: 700; }

.kyc-section { background: #f8f8f8; border-radius: 12px; padding: 14px; margin: 10px 0; border: 2px dashed var(--border); }
.kyc-section.uploaded { border-color: var(--green); background: #f0fff4; border-style: solid; }
.kyc-section h4 { font-size: 14px; font-weight: 800; margin-bottom: 8px; }
.kyc-section .upload-status { font-size: 12px; color: var(--muted); }

.spinner { display: inline-block; width: 20px; height: 20px; border: 3px solid rgba(255,255,255,0.3); border-top-color: #fff; border-radius: 50%; animation: spin 0.8s linear infinite; vertical-align: middle; }
@keyframes spin { to { transform: rotate(360deg); } }

#toast { position: fixed; bottom: 80px; left: 50%; transform: translateX(-50%) translateY(20px); background: rgba(26,26,46,0.95); color: #fff; padding: 12px 20px; border-radius: 12px; font-size: 14px; font-weight: 600; z-index: 9999; opacity: 0; transition: all 0.3s; white-space: nowrap; pointer-events: none; max-width: 90vw; text-align: center; }
#toast.show { opacity: 1; transform: translateX(-50%) translateY(0); }

.searching-animation { text-align: center; padding: 40px 20px; }
.search-ring { width: 80px; height: 80px; border: 4px solid var(--border); border-top-color: var(--primary); border-radius: 50%; animation: spin 1.2s linear infinite; margin: 0 auto 16px; }

.bottom-nav { position: fixed; bottom: 0; left: 0; right: 0; background: #fff; border-top: 1px solid var(--border); display: flex; z-index: 99; box-shadow: 0 -4px 20px rgba(0,0,0,0.08); }
.nav-item { flex: 1; padding: 10px 4px; text-align: center; cursor: pointer; transition: color 0.2s; color: var(--muted); font-size: 10px; font-weight: 700; display: flex; flex-direction: column; align-items: center; gap: 2px; }
.nav-item.active { color: var(--primary); }
.nav-item .nav-icon { font-size: 22px; }
.page-with-nav { padding-bottom: 70px; }

.section-label { font-size: 11px; font-weight: 800; color: var(--muted); text-transform: uppercase; letter-spacing: 1px; padding: 8px 16px 4px; }

.location-input-wrap { position: relative; }
.location-input-wrap input { padding-right: 44px; }
.location-input-wrap .loc-icon { position: absolute; right: 12px; top: 50%; transform: translateY(-50%); font-size: 20px; cursor: pointer; }

.payment-row { display: flex; gap: 8px; margin: 8px 0; }
.payment-opt { flex: 1; border: 2px solid var(--border); border-radius: 12px; padding: 12px 6px; text-align: center; cursor: pointer; transition: all 0.2s; }
.payment-opt.selected { border-color: var(--primary); background: #fff3ee; }
.payment-opt .p-icon { font-size: 22px; }
.payment-opt .p-label { font-size: 12px; font-weight: 700; margin-top: 4px; }

.sos-btn { background: var(--red); color: #fff; border: none; border-radius: 50%; width: 60px; height: 60px; font-size: 24px; cursor: pointer; animation: pulse-sos 2s infinite; }
@keyframes pulse-sos { 0%,100% { box-shadow: 0 0 0 0 rgba(255,61,87,0.4); } 50% { box-shadow: 0 0 0 12px rgba(255,61,87,0); } }

.modal-overlay { position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.6); z-index: 500; display: flex; align-items: flex-end; }
.modal-sheet { background: #fff; border-radius: 24px 24px 0 0; padding: 24px 16px; width: 100%; max-height: 80vh; overflow-y: auto; animation: slideUp 0.3s ease; }
@keyframes slideUp { from { transform: translateY(100%); } to { transform: translateY(0); } }
.modal-handle { width: 40px; height: 4px; background: var(--border); border-radius: 4px; margin: 0 auto 16px; }

.approval-banner { background: #FFF3E0; border: 1.5px solid #FFB300; border-radius: 12px; padding: 14px; margin: 10px; }
.approval-banner h4 { color: #E65100; font-size: 15px; font-weight: 800; }
.approval-banner p { color: #BF360C; font-size: 13px; margin-top: 4px; }

.trial-banner { background: linear-gradient(135deg,#e3f2fd,#bbdefb); border: 1.5px solid var(--blue); border-radius: 12px; padding: 14px; margin: 10px; }
.trial-banner h4 { color: #1565C0; font-size: 15px; font-weight: 800; }
.trial-banner p { color: #1976D2; font-size: 13px; margin-top: 4px; }

.free-badge { background: linear-gradient(135deg, #00C853, #00A344); color: #fff; border-radius: 12px; padding: 12px 16px; margin: 10px; display: flex; align-items: center; gap: 12px; }
.free-badge .fb-icon { font-size: 28px; }
.free-badge h4 { font-size: 15px; font-weight: 800; }
.free-badge p { font-size: 12px; opacity: 0.9; margin-top: 2px; }

.pickup-mode-row { display: flex; gap: 8px; margin: 0 0 8px; }
.pickup-mode-btn { flex: 1; padding: 8px; border-radius: 10px; border: 2px solid var(--border); background: #f8f8f8; font-family: 'Nunito', sans-serif; font-size: 12px; font-weight: 700; cursor: pointer; text-align: center; transition: all 0.2s; }
.pickup-mode-btn.active { border-color: var(--primary); background: #fff3ee; color: var(--primary); }

.notif-banner { background: linear-gradient(135deg, var(--purple), #5c35cc); color: #fff; border-radius: 12px; padding: 12px 16px; margin: 10px; display: flex; align-items: center; justify-content: space-between; gap: 12px; }
.notif-banner p { font-size: 13px; font-weight: 700; flex: 1; }
.notif-banner button { background: #fff; color: var(--purple); border: none; border-radius: 8px; padding: 6px 12px; font-size: 12px; font-weight: 800; font-family: 'Nunito', sans-serif; cursor: pointer; white-space: nowrap; }

.live-dot { display: inline-block; width: 8px; height: 8px; background: var(--green); border-radius: 50%; animation: pulse-dot 1.5s infinite; margin-right: 5px; }
@keyframes pulse-dot { 0%,100% { box-shadow: 0 0 0 0 rgba(0,200,83,0.5); } 50% { box-shadow: 0 0 0 6px rgba(0,200,83,0); } }

.doc-optional-badge { display: inline-block; background: #e3f2fd; color: #1565C0; font-size: 11px; font-weight: 800; padding: 3px 8px; border-radius: 8px; margin-left: 6px; }
.route-info-bar { background: linear-gradient(135deg,#fff3ee,#ffe8dc); border-radius: 12px; padding: 10px 14px; margin: 4px 10px; display: flex; align-items: center; justify-content: space-between; border: 1px solid #ffcdb5; }
.route-info-bar .ri-item { text-align: center; }
.route-info-bar .ri-val { font-size: 18px; font-weight: 900; color: var(--primary); }
.route-info-bar .ri-lbl { font-size: 10px; color: var(--muted); font-weight: 700; text-transform: uppercase; }

/* Leaflet popup fix */
.leaflet-popup-content-wrapper { border-radius: 12px !important; font-family: 'Nunito', sans-serif !important; }
</style>
</head>
<body>

<div id="toast"></div>

<!-- ===================== LANDING ===================== -->
<div id="screen-landing" class="screen active">
  <div class="landing-hero">
    <div class="logo">Ride<span>Go</span></div>
    <div class="tagline">Fast · Safe · Reliable rides at your doorstep</div>
    <div class="hero-icon">🚀</div>
  </div>
  <div class="landing-cards">
    <div class="role-card" onclick="App.goUserBooking()">
      <div class="role-icon">🙋</div>
      <div class="role-info">
        <h3>Book a Ride</h3>
        <p>Find bikes, autos, cars instantly</p>
      </div>
      <div class="arrow">›</div>
    </div>

    <div class="role-card" onclick="App.showAdminLogin()">
      <div class="role-icon">🛠</div>
      <div class="role-info">
        <h3>Admin Panel</h3>
        <p>Manage rides, drivers &amp; payments</p>
      </div>
      <div class="arrow">›</div>
    </div>
  </div>
</div>

<!-- ===================== DRIVER LOGIN ===================== -->
<div id="screen-driver-login" class="screen">
  <div class="app-header">
    <div style="font-size:18px;font-weight:800;color:#fff">Driver Login</div>
    <button class="btn btn-gray btn-sm" onclick="App.showScreen('screen-landing')">← Back</button>
  </div>
  <div class="card" style="margin-top:16px">
    <div class="card-title">🏍️ Welcome Back, Driver</div>
    <label>Email</label>
    <input id="d-login-email" type="email" placeholder="driver@email.com">
    <label>Password</label>
    <input id="d-login-pass" type="password" placeholder="••••••••">
    <button class="btn btn-primary" onclick="App.driverLogin()">Login</button>
    <button class="btn btn-outline" onclick="App.showScreen('screen-driver-signup')">New Driver? Register Here</button>
    <div style="text-align:center;margin-top:8px"><span style="font-size:13px;color:var(--muted);cursor:pointer" onclick="App.forgotPassword('driver')">Forgot password?</span></div>
  </div>
</div>

<!-- ===================== DRIVER SIGNUP ===================== -->
<div id="screen-driver-signup" class="screen">
  <div class="app-header">
    <div style="font-size:18px;font-weight:800;color:#fff">Driver Registration</div>
    <button class="btn btn-gray btn-sm" onclick="App.showScreen('screen-driver-login')">← Back</button>
  </div>
  <!-- 3-day trial banner -->
  <div style="background:linear-gradient(135deg,#00C853,#00A344);padding:14px 16px;color:#fff">
    <p style="font-size:15px;font-weight:800">⚡ Start Driving Instantly — 3-Day Free Trial!</p>
    <p style="font-size:13px;opacity:0.9;margin-top:4px">Register now and start earning TODAY. Upload documents anytime within 3 days.</p>
  </div>
  <div class="card">
    <div class="card-title">Personal Details</div>
    <label>Full Name</label>
    <input id="s-name" placeholder="As on Aadhaar card">
    <label>Email</label>
    <input id="s-email" type="email" placeholder="your@email.com">
    <label>Phone Number</label>
    <input id="s-phone" type="tel" placeholder="+91 XXXXX XXXXX">
    <label>Password</label>
    <input id="s-pass" type="password" placeholder="Min 8 characters">
    <label>Vehicle Type</label>
    <select id="s-vehicle">
      <option value="">Select vehicle type</option>
      <option>Bike</option><option>Auto</option><option>Car</option>
    </select>
    <label>Vehicle Number</label>
    <input id="s-vnum" placeholder="e.g. TS09AB1234">
    <label>UPI ID (for payouts) <span style="font-size:11px;color:var(--muted);font-weight:400">(optional now)</span></label>
    <input id="s-upi" placeholder="name@upi or phone@bank">
    <label>Bank Account Number <span style="font-size:11px;color:var(--muted);font-weight:400">(optional now)</span></label>
    <input id="s-bank-acc" placeholder="Account number">
    <label>IFSC Code <span style="font-size:11px;color:var(--muted);font-weight:400">(optional now)</span></label>
    <input id="s-ifsc" placeholder="e.g. SBIN0001234">
    <label>Bank Name <span style="font-size:11px;color:var(--muted);font-weight:400">(optional now)</span></label>
    <input id="s-bank-name" placeholder="e.g. State Bank of India">
  </div>
  <div class="card">
    <div class="card-title">📄 KYC Documents <span class="doc-optional-badge">Optional — Upload within 3 days</span></div>
    <p style="font-size:13px;color:var(--muted);margin-bottom:12px">You can start driving immediately. Upload documents within 3 days to keep your account active.</p>
    <div class="kyc-section" id="kyc-licence">
      <h4>🪪 Driving Licence (Front &amp; Back)</h4>
      <input type="file" id="file-licence" accept="image/*,application/pdf" onchange="App.handleFileUpload('licence', this)">
      <p class="upload-status" id="status-licence">Optional — upload anytime</p>
    </div>
    <div class="kyc-section" id="kyc-rc">
      <h4>📋 Vehicle RC (Registration Certificate)</h4>
      <input type="file" id="file-rc" accept="image/*,application/pdf" onchange="App.handleFileUpload('rc', this)">
      <p class="upload-status" id="status-rc">Optional — upload anytime</p>
    </div>
    <div class="kyc-section" id="kyc-aadhaar">
      <h4>🪪 Aadhaar Card</h4>
      <input type="file" id="file-aadhaar" accept="image/*,application/pdf" onchange="App.handleFileUpload('aadhaar', this)">
      <p class="upload-status" id="status-aadhaar">Optional — upload anytime</p>
    </div>
    <div class="kyc-section" id="kyc-selfie">
      <h4>🤳 Profile Selfie</h4>
      <input type="file" id="file-selfie" accept="image/*" capture="user" onchange="App.handleFileUpload('selfie', this)">
      <p class="upload-status" id="status-selfie">Optional — upload anytime</p>
    </div>
  </div>
  <div style="padding:0 10px 16px">
    <button class="btn btn-green" id="signup-btn" onclick="App.driverSignup()">🚀 Register &amp; Start Driving Now →</button>
    <p style="font-size:12px;color:var(--muted);text-align:center;margin-top:8px">By registering, you agree to RideGo's Terms &amp; Privacy Policy</p>
  </div>
</div>

<!-- ===================== ADMIN LOGIN ===================== -->
<div id="screen-admin-login" class="screen">
  <div class="app-header">
    <div style="font-size:18px;font-weight:800;color:#fff">Admin Login</div>
    <button class="btn btn-gray btn-sm" onclick="App.showScreen('screen-landing')">← Back</button>
  </div>
  <div class="card" style="margin-top:16px">
    <div class="card-title">🛠 Admin Access</div>
    <label>Admin Email</label>
    <input id="a-login-email" type="email" placeholder="admin email" value="bonagirispinoj@gmail.com">
    <label>Password</label>
    <input id="a-login-pass" type="password" placeholder="••••••••">
    <button class="btn btn-secondary" onclick="App.adminLogin()" id="admin-login-btn">Login as Admin</button>
    <div style="text-align:center;margin-top:8px"><span style="font-size:13px;color:var(--muted);cursor:pointer" onclick="App.forgotPassword('admin')">Forgot password?</span></div>
  </div>
</div>

<!-- ===================== USER BOOKING ===================== -->
<div id="screen-user-booking" class="screen page-with-nav">
  <div class="app-header">
    <div style="display:flex;align-items:center;gap:10px">
      <button class="btn btn-gray btn-sm" style="margin:0;padding:6px 10px;font-size:18px;background:rgba(255,255,255,0.15);color:#fff;border:none" onclick="App.showScreen('screen-landing')">←</button>
      <div>
        <div style="font-size:18px;font-weight:800;color:#fff">Book Ride</div>
        <div class="header-sub" id="user-location-sub">Getting your location...</div>
      </div>
    </div>
    <button class="sos-btn" style="width:40px;height:40px;font-size:16px;border-radius:8px" onclick="App.triggerSOS()">SOS</button>
  </div>
  <div id="notif-banner" class="notif-banner" style="display:none">
    <p>🔔 Allow notifications for real-time ride updates</p>
    <button onclick="App.requestNotifPermission()">Allow</button>
  </div>
  <!-- Route map (shows pickup pin initially, route after drop is selected) -->
  <div class="map-container" id="pickup-map-container" style="height:260px">
    <div id="pickup-map" style="width:100%;height:100%;background:#dde1e5;display:flex;align-items:center;justify-content:center;font-size:14px;color:#666">📍 Loading map...</div>
    <button class="locate-btn" onclick="App.recenterPickup()">🎯</button>
  </div>
  <!-- Route info bar (shown after route is calculated) -->
  <div id="route-info-bar" style="display:none" class="route-info-bar">
    <div class="ri-item"><div class="ri-val" id="ri-km">—</div><div class="ri-lbl">Distance</div></div>
    <div class="ri-item"><div class="ri-val" id="ri-time">—</div><div class="ri-lbl">Est. Time</div></div>
    <div class="ri-item"><div class="ri-val" id="ri-fare">—</div><div class="ri-lbl">Fare</div></div>
  </div>
  <div class="card" style="margin-top:0">
    <label>📍 Pickup Location</label>
    <div class="pickup-mode-row">
      <button class="pickup-mode-btn active" id="pm-live" onclick="App.setPickupMode('live')">📡 Live GPS</button>
      <button class="pickup-mode-btn" id="pm-manual" onclick="App.setPickupMode('manual')">✏️ Manual</button>
    </div>
    <div class="location-input-wrap">
      <input id="pickup-input" placeholder="Your pickup address" oninput="App.pickupInputChanged()">
      <span class="loc-icon" onclick="App.recenterPickup()">🎯</span>
    </div>
    <div id="pickup-suggestions" style="display:none;background:#f8f8f8;border-radius:8px;margin-top:-8px;margin-bottom:8px;overflow:hidden"></div>
    <label>🏁 Drop Location</label>
    <div class="location-input-wrap">
      <input id="drop-input" placeholder="Enter destination" oninput="App.dropInputChanged()">
      <span class="loc-icon" onclick="App.searchDropOnMaps()">🗺</span>
    </div>
    <div id="drop-suggestions" style="display:none;background:#f8f8f8;border-radius:8px;margin-top:-8px;margin-bottom:8px;overflow:hidden"></div>
  </div>
  <div class="section-label">Choose Vehicle</div>
  <div style="padding:0 10px">
    <div class="vehicle-grid" id="vehicle-grid">
      <div class="vehicle-option selected" onclick="App.selectVehicle(this,'Bike',14,'🏍️')" data-vehicle="Bike">
        <span class="v-icon">🏍️</span><div class="v-name">Bike</div><div class="v-price">₹14/km</div>
      </div>
      <div class="vehicle-option" onclick="App.selectVehicle(this,'Auto',22,'🛺')" data-vehicle="Auto">
        <span class="v-icon">🛺</span><div class="v-name">Auto</div><div class="v-price">₹22/km</div>
      </div>
      <div class="vehicle-option" onclick="App.selectVehicle(this,'Car',30,'🚗')" data-vehicle="Car">
        <span class="v-icon">🚗</span><div class="v-name">Car</div><div class="v-price">₹30/km</div>
      </div>

    </div>
  </div>
  <div class="card" id="fare-preview">
    <div class="fare-box">
      <div class="fare-label">Estimated Fare</div>
      <div class="fare-amount" id="fare-display">₹—</div>
      <div style="font-size:12px;color:var(--muted);margin-top:4px" id="dist-display">Enter pickup &amp; drop to see estimate</div>
    </div>
    <label>Payment Method</label>
    <div class="payment-row">
      <div class="payment-opt selected" id="pay-cash" onclick="App.selectPayment('cash')">
        <div class="p-icon">💵</div><div class="p-label">Cash</div>
      </div>
      <div class="payment-opt" id="pay-upi" onclick="App.selectPayment('upi')">
        <div class="p-icon">📱</div><div class="p-label">UPI</div>
      </div>
      <div class="payment-opt" id="pay-wallet" onclick="App.selectPayment('wallet')">
        <div class="p-icon">💳</div><div class="p-label">Wallet</div>
      </div>
    </div>
  </div>
  <div class="card">
    <div class="card-title">Your Details</div>
    <label>Your Name</label>
    <input id="user-name-input" placeholder="Full name">
    <label>Phone Number</label>
    <input id="user-phone-input" type="tel" placeholder="+91 XXXXX XXXXX">
    <label>Special Instructions (optional)</label>
    <textarea id="user-note" placeholder="e.g. Call on arrival, fragile goods, etc."></textarea>
    <button class="btn btn-primary" onclick="App.bookRide()" id="book-btn">🚀 Book Now</button>
  </div>
</div>

<!-- BOTTOM NAV (user) -->
<div id="user-bottom-nav" class="bottom-nav" style="display:none">
  <div class="nav-item active" onclick="App.userNav('booking')" id="unav-booking">
    <span class="nav-icon">🏠</span>Book
  </div>
  <div class="nav-item" onclick="App.userNav('rides')" id="unav-rides">
    <span class="nav-icon">🕒</span>Rides
  </div>
  <div class="nav-item" onclick="App.userNav('profile')" id="unav-profile">
    <span class="nav-icon">👤</span>Profile
  </div>
</div>

<!-- ===================== SEARCHING DRIVER ===================== -->
<div id="screen-searching" class="screen">
  <div class="app-header">
    <div style="font-size:18px;font-weight:800;color:#fff">Finding Driver</div>
    <button class="btn btn-red btn-sm" onclick="App.cancelSearch()">Cancel</button>
  </div>
  <div class="searching-animation">
    <div class="search-ring"></div>
    <h3 style="font-size:18px;font-weight:800;margin-bottom:8px">Searching nearby drivers</h3>
    <p style="color:var(--muted);font-size:14px" id="search-status-text">Searching for available drivers...</p>
    <div style="margin-top:8px;font-size:12px;color:var(--muted)" id="search-attempt-text"></div>
    <div id="search-booking-summary" style="margin-top:20px"></div>
  </div>
  <div class="card" style="margin-top:20px;text-align:center">
    <p style="font-size:13px;color:var(--muted)">If no driver found in 1 minute, we'll search again automatically.</p>
  </div>
</div>

<!-- ===================== RIDE ACTIVE ===================== -->
<div id="screen-ride-active" class="screen">
  <div class="app-header">
    <div style="font-size:18px;font-weight:800;color:#fff">
      <span class="live-dot"></span>Ride In Progress
    </div>
    <button class="sos-btn" style="width:40px;height:40px;font-size:14px;border-radius:8px" onclick="App.triggerSOS()">SOS</button>
  </div>
  <div class="map-container" style="height:280px">
    <div id="active-map" style="width:100%;height:100%;background:#dde1e5;display:flex;align-items:center;justify-content:center">🗺 Loading live map...</div>
  </div>
  <div id="driver-info-section"></div>
  <div class="tracking-steps" id="tracking-steps"></div>
  <div class="card" id="active-ride-actions"></div>
</div>

<!-- ===================== RIDE DONE ===================== -->
<div id="screen-ride-done" class="screen">
  <div class="app-header">
    <button class="btn btn-gray btn-sm" onclick="App.goUserBooking()">← Back</button>
  </div>
  <div style="text-align:center;padding:40px 20px 20px">
    <div style="font-size:60px">🎉</div>
    <h2 style="font-size:24px;font-weight:900;margin:12px 0">Ride Complete!</h2>
    <p style="color:var(--muted);font-size:15px">Thank you for riding with RideGo</p>
  </div>
  <div class="card"><div class="card-title">Ride Summary</div><div id="ride-done-summary"></div></div>
  <div class="card">
    <div class="card-title">⭐ Rate Your Driver</div>
    <div style="display:flex;justify-content:center;gap:8px;margin:12px 0" id="star-rating">
      <span style="font-size:32px;cursor:pointer" onclick="App.setRating(1)">☆</span>
      <span style="font-size:32px;cursor:pointer" onclick="App.setRating(2)">☆</span>
      <span style="font-size:32px;cursor:pointer" onclick="App.setRating(3)">☆</span>
      <span style="font-size:32px;cursor:pointer" onclick="App.setRating(4)">☆</span>
      <span style="font-size:32px;cursor:pointer" onclick="App.setRating(5)">☆</span>
    </div>
    <textarea id="ride-feedback" placeholder="Any feedback? (optional)"></textarea>
    <button class="btn btn-primary" onclick="App.submitRating()">Submit Rating</button>
    <button class="btn btn-gray" onclick="App.goUserBooking()">Skip &amp; Book Another Ride</button>
  </div>
</div>

<!-- ===================== DRIVER DASHBOARD ===================== -->
<div id="screen-driver" class="screen page-with-nav">
  <div class="app-header">
    <div>
      <div style="font-size:18px;font-weight:800;color:#fff" id="driver-header-name">Driver Dashboard</div>
      <div class="header-sub" id="driver-header-status">Loading...</div>
    </div>
    <button class="btn btn-gray btn-sm" onclick="App.driverLogout()">Logout</button>
  </div>
  <div id="driver-approval-banner" style="display:none"></div>
  <div class="duty-toggle" id="duty-toggle-section" style="display:none">
    <div class="toggle-info">
      <h3 id="duty-label">Go Online</h3>
      <p id="duty-sublabel">Tap to start accepting rides</p>
    </div>
    <label class="toggle-switch">
      <input type="checkbox" id="duty-toggle" onchange="App.toggleDuty(this.checked)">
      <span class="toggle-slider"></span>
    </label>
  </div>
  <div id="driver-main-content"></div>
</div>

<!-- DRIVER BOTTOM NAV -->
<div id="driver-bottom-nav" class="bottom-nav" style="display:none">
  <div class="nav-item active" onclick="App.driverNav('rides')" id="dnav-rides">
    <span class="nav-icon">🏠</span>Rides
  </div>
  <div class="nav-item" onclick="App.driverNav('earnings')" id="dnav-earnings">
    <span class="nav-icon">💰</span>Earn
  </div>
  <div class="nav-item" onclick="App.driverNav('withdraw')" id="dnav-withdraw">
    <span class="nav-icon">🏧</span>Withdraw
  </div>
  <div class="nav-item" onclick="App.driverNav('profile')" id="dnav-profile">
    <span class="nav-icon">👤</span>Profile
  </div>
</div>

<!-- ===================== ADMIN DASHBOARD ===================== -->
<div id="screen-admin" class="screen page-with-nav">
  <div class="app-header">
    <div>
      <div style="font-size:18px;font-weight:800;color:#fff">Admin Panel</div>
      <div class="header-sub">RideGo Management</div>
    </div>
    <button class="btn btn-gray btn-sm" onclick="App.adminLogout()">Logout</button>
  </div>
  <div class="admin-stat-grid" id="admin-stats-grid"></div>
  <div class="free-badge">
    <div class="fb-icon">🎫</div>
    <div>
      <h4>Free Driver Access (Admin Privilege)</h4>
      <p>Switch to driver mode — no documents required</p>
    </div>
    <button class="btn btn-sm" style="background:#fff;color:var(--green-dark);white-space:nowrap;margin:0" onclick="App.adminSwitchToDriver()">Drive Now</button>
  </div>
  <div class="tabs" id="admin-tabs">
    <button class="tab-btn active" onclick="App.adminTab('rides')">All Rides</button>
    <button class="tab-btn" onclick="App.adminTab('kyc')">🔍 KYC</button>
    <button class="tab-btn" onclick="App.adminTab('drivers')">Drivers</button>
    <button class="tab-btn" onclick="App.adminTab('withdrawals')">🏧 Payouts</button>
    <button class="tab-btn" onclick="App.adminTab('analytics')">📊 Stats</button>
  </div>
  <div id="admin-content" style="padding-bottom:70px"></div>
</div>

<!-- ADMIN BOTTOM NAV -->
<div id="admin-bottom-nav" class="bottom-nav" style="display:none">
  <div class="nav-item active" onclick="App.adminTab('rides')" id="anav-rides">
    <span class="nav-icon">🚗</span>Rides
  </div>
  <div class="nav-item" onclick="App.adminTab('kyc')" id="anav-kyc">
    <span class="nav-icon">🔍</span>KYC
  </div>
  <div class="nav-item" onclick="App.adminTab('withdrawals')" id="anav-withdrawals">
    <span class="nav-icon">🏧</span>Payouts
  </div>
  <div class="nav-item" onclick="App.adminTab('analytics')" id="anav-analytics">
    <span class="nav-icon">📊</span>Stats
  </div>
</div>

<!-- ===================== ADMIN AS DRIVER ===================== -->
<div id="screen-admin-driver" class="screen page-with-nav">
  <div class="app-header">
    <div>
      <div style="font-size:18px;font-weight:800;color:#fff">Admin Driver Mode</div>
      <div class="header-sub">Free Pass — No Documents Required</div>
    </div>
    <button class="btn btn-gray btn-sm" onclick="App.exitAdminDriverMode()">← Admin</button>
  </div>
  <div class="free-badge" style="margin:10px">
    <div class="fb-icon">🎫</div>
    <div><h4>Free Drive Access Active</h4><p>Admin — no commission, no KYC required</p></div>
  </div>
  <div class="duty-toggle" id="admin-duty-toggle-section">
    <div class="toggle-info">
      <h3 id="admin-duty-label">Go Online</h3>
      <p id="admin-duty-sublabel">Tap to accept rides</p>
    </div>
    <label class="toggle-switch">
      <input type="checkbox" id="admin-duty-toggle" onchange="App.adminDriverToggleDuty(this.checked)">
      <span class="toggle-slider"></span>
    </label>
  </div>
  <div id="admin-driver-content"></div>
</div>

<!-- ADMIN-DRIVER BOTTOM NAV -->
<div id="admin-driver-bottom-nav" class="bottom-nav" style="display:none">
  <div class="nav-item active" onclick="App.adminDriverNav('rides')" id="adnav-rides">
    <span class="nav-icon">🏠</span>Rides
  </div>
  <div class="nav-item" onclick="App.adminDriverNav('earnings')" id="adnav-earnings">
    <span class="nav-icon">💰</span>Earn
  </div>
  <div class="nav-item" onclick="App.adminTab('rides');App.exitAdminDriverMode2()" id="adnav-admin">
    <span class="nav-icon">🛠</span>Admin
  </div>
</div>

<!-- ===================== USER RIDES ===================== -->
<div id="screen-user-rides" class="screen page-with-nav">
  <div class="app-header">
    <div style="font-size:18px;font-weight:800;color:#fff">My Rides</div>
  </div>
  <div id="user-rides-list" style="padding-top:8px"></div>
</div>

<!-- ===================== USER PROFILE ===================== -->
<div id="screen-user-profile" class="screen page-with-nav">
  <div class="app-header">
    <div style="font-size:18px;font-weight:800;color:#fff">My Profile</div>
  </div>
  <div class="card" style="margin-top:16px;text-align:center">
    <div style="font-size:56px">👤</div>
    <h3 id="profile-name" style="margin-top:8px;font-size:18px;font-weight:800">Guest User</h3>
    <p style="color:var(--muted);font-size:13px">Total rides: <span id="profile-ride-count">0</span></p>
  </div>
  <div class="card">
    <div class="card-title">Save Your Details</div>
    <label>Name</label><input id="profile-name-input" placeholder="Your name">
    <label>Phone</label><input id="profile-phone-input" type="tel" placeholder="Phone number">
    <button class="btn btn-primary" onclick="App.saveUserProfile()">Save Profile</button>
  </div>
  <div class="card">
    <div class="card-title">📞 Emergency Contact</div>
    <label>Name</label><input id="emer-name" placeholder="Emergency contact name">
    <label>Phone</label><input id="emer-phone" type="tel" placeholder="Emergency phone">
    <button class="btn btn-outline" onclick="App.saveEmergencyContact()">Save Emergency Contact</button>
  </div>
  <div style="padding:10px">
    <button class="btn btn-gray" onclick="App.goUserBooking()">← Back to Booking</button>
  </div>
</div>

<!-- ===================== FIREBASE + APP LOGIC ===================== -->
<script type="module">
import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
import {
  getFirestore, collection, addDoc, onSnapshot, updateDoc,
  doc, query, where, runTransaction, setDoc, getDoc, getDocs,
  orderBy, limit, serverTimestamp, deleteDoc, increment
} from "https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore.js";
import {
  getAuth, createUserWithEmailAndPassword,
  signInWithEmailAndPassword, signOut, sendPasswordResetEmail
} from "https://www.gstatic.com/firebasejs/10.7.1/firebase-auth.js";

// ─── FIREBASE INIT ─────────────────────────────────────────────────────────
const firebaseConfig = {
  apiKey: "AIzaSyBIebPXVjzVBZl380ZCELg2LUSCLr-6QrE",
  authDomain: "neurocoin-ntc.firebaseapp.com",
  databaseURL: "https://neurocoin-ntc-default-rtdb.firebaseio.com",
  projectId: "neurocoin-ntc",
  storageBucket: "neurocoin-ntc.firebasestorage.app",
  messagingSenderId: "1040732555800",
  appId: "1:1040732555800:web:55e63b5ff81781c6b1916d"
};
const fbApp = initializeApp(firebaseConfig);
const db    = getFirestore(fbApp);
const auth  = getAuth(fbApp);

const ADMIN_EMAIL = "bonagirispinoj@gmail.com";

// ─── VEHICLE RATES ──────────────────────────────────────────────────────────
const VEHICLE_RATES = {
  "Bike":    { base: 20, perKm: 14, icon: "🏍️", commission: 0.20 },
  "Auto":    { base: 25, perKm: 22, icon: "🛺",  commission: 0.20 },
  "Car":     { base: 40, perKm: 30, icon: "🚗",  commission: 0.20 }
};

// ─── STATE ──────────────────────────────────────────────────────────────────
let state = {
  currentUser: null, role: null,
  userLocation: { lat: null, lng: null, address: "" },
  dropLocation: null,
  selectedVehicle: { name: "Bike", ...VEHICLE_RATES["Bike"] },
  selectedPayment: "cash",
  currentRideId: null,
  activeRideSub: null,
  driverRidesSub: null,
  driverDuty: false,
  uploadedDocs: {},
  pendingRating: null,
  userProfile: JSON.parse(localStorage.getItem("ridego_profile") || "{}"),
  currentRating: 0,
  estimatedFare: 0,
  estimatedKm: 0,
  pickupMode: "live",
  adminDriverDuty: false,
  adminDriverRidesSub: null
};

let unsubAdmin = null;
let locationWatcher = null;

// ─── LEAFLET MAP INSTANCES ──────────────────────────────────────────────────
let pickupLeafletMap = null;
let routePolyline    = null;
let pickupMarker     = null;
let dropMarker       = null;
let activeRideMap    = null;
let driverLiveMarker = null;
let activeRouteLayer = null;

// ─── LEAFLET CUSTOM ICONS ──────────────────────────────────────────────────
function makeIcon(emoji, size = 28) {
  return L.divIcon({
    html: `<div style="font-size:${size}px;line-height:1;filter:drop-shadow(0 2px 4px rgba(0,0,0,0.4))">${emoji}</div>`,
    className: "",
    iconSize: [size, size],
    iconAnchor: [size/2, size]
  });
}

// ─── INIT OR RESET PICKUP MAP ───────────────────────────────────────────────
function ensurePickupMap(lat, lng) {
  const container = document.getElementById("pickup-map");
  if (!container) return null;

  if (!document.getElementById("lmap-pickup")) {
    container.innerHTML = '<div id="lmap-pickup" style="width:100%;height:100%;z-index:1"></div>';
  }
  if (!pickupLeafletMap) {
    try {
      pickupLeafletMap = L.map("lmap-pickup", {
        zoomControl: true, scrollWheelZoom: false, attributionControl: false
      }).setView([lat || 17.9689, lng || 79.5941], 13);
      L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", {
        maxZoom: 19,
        attribution: '© OpenStreetMap'
      }).addTo(pickupLeafletMap);
    } catch(e) {
      console.warn("Map init error:", e);
    }
  }
  return pickupLeafletMap;
}

function updatePickupMap(lat, lng) {
  if (!lat) { lat = state.userLocation.lat; lng = state.userLocation.lng; }
  if (!lat) return;
  const m = ensurePickupMap(lat, lng);
  if (!m) return;
  if (pickupMarker) m.removeLayer(pickupMarker);
  pickupMarker = L.marker([lat, lng], { icon: makeIcon("📍") }).addTo(m);
  // Only fly to pickup if no route drawn yet
  if (!routePolyline) m.setView([lat, lng], 14);
}

// ─── DRAW ROUTE ON MAP (OSRM) ─────────────────────────────────────────────
async function drawRoute(pLat, pLng, dLat, dLng) {
  try {
    const url = `https://router.project-osrm.org/route/v1/driving/${pLng},${pLat};${dLng},${dLat}?overview=full&geometries=geojson`;
    const resp = await fetch(url, { signal: AbortSignal.timeout(8000) });
    const data = await resp.json();
    if (!data.routes || !data.routes.length) throw new Error("no route");

    const route  = data.routes[0];
    const kmReal = route.distance / 1000;
    const mins   = Math.ceil(route.duration / 60);
    const coords = route.geometry.coordinates.map(c => [c[1], c[0]]); // lng,lat → lat,lng

    const m = ensurePickupMap(pLat, pLng);
    if (!m) return { km: kmReal, mins };

    if (routePolyline) m.removeLayer(routePolyline);
    if (pickupMarker)  m.removeLayer(pickupMarker);
    if (dropMarker)    m.removeLayer(dropMarker);

    routePolyline = L.polyline(coords, { color: "#FF6B35", weight: 5, opacity: 0.85 }).addTo(m);
    pickupMarker  = L.marker([pLat, pLng], { icon: makeIcon("📍") }).addTo(m);
    dropMarker    = L.marker([dLat, dLng], { icon: makeIcon("🏁") }).addTo(m);

    m.fitBounds(routePolyline.getBounds(), { padding: [30, 30] });
    return { km: kmReal, mins };
  } catch (e) {
    // Fallback haversine
    const km = haversineKm(pLat, pLng, dLat, dLng) * 1.25;
    return { km, mins: Math.ceil(km * 3) };
  }
}

// ─── ACTIVE RIDE MAP (LEAFLET) ────────────────────────────────────────────
function ensureActiveMap(lat, lng) {
  const container = document.getElementById("active-map");
  if (!container) return null;
  if (!document.getElementById("lmap-active")) {
    container.innerHTML = '<div id="lmap-active" style="width:100%;height:100%;z-index:1"></div>';
  }
  if (!activeRideMap) {
    activeRideMap = L.map("lmap-active", {
      zoomControl: false, attributionControl: false
    }).setView([lat, lng], 14);
    L.tileLayer("https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png", { maxZoom: 19 }).addTo(activeRideMap);
  }
  return activeRideMap;
}

function updateActiveRideMap(dLat, dLng, pLat, pLng, dropLat, dropLng) {
  if (!dLat) return;
  const m = ensureActiveMap(dLat, dLng);
  if (!m) return;
  if (driverLiveMarker) m.removeLayer(driverLiveMarker);
  driverLiveMarker = L.marker([dLat, dLng], { icon: makeIcon("🏍️", 30) }).addTo(m);
  m.setView([dLat, dLng], 15);
}

// ─── GPS WATCH ────────────────────────────────────────────────────────────
function startGPS() {
  if (locationWatcher !== null) return;
  if (!navigator.geolocation) { toast("⚠️ GPS not supported"); return; }
  locationWatcher = navigator.geolocation.watchPosition(
    pos => {
      state.userLocation.lat = pos.coords.latitude;
      state.userLocation.lng = pos.coords.longitude;
      if (state.pickupMode === "live") {
        reverseGeocode(pos.coords.latitude, pos.coords.longitude);
        updatePickupMap(pos.coords.latitude, pos.coords.longitude);
      }
      if (state.role === "driver" && state.driverDuty && state.currentUser) {
        updateDoc(doc(db, "users", state.currentUser.uid), {
          lat: pos.coords.latitude, lng: pos.coords.longitude
        }).catch(() => {});
      }
    },
    err => {
      const el = document.getElementById("user-location-sub");
      if (el) el.textContent = "Enable GPS for accurate location";
    },
    { enableHighAccuracy: true, maximumAge: 8000, timeout: 15000 }
  );
}
startGPS();

async function reverseGeocode(lat, lng) {
  try {
    const r = await fetch(`https://nominatim.openstreetmap.org/reverse?lat=${lat}&lon=${lng}&format=json`);
    const d = await r.json();
    state.userLocation.address = d.display_name || `${lat.toFixed(4)}, ${lng.toFixed(4)}`;
    const el = document.getElementById("pickup-input");
    if (el && state.pickupMode === "live") el.value = state.userLocation.address;
    const sub = document.getElementById("user-location-sub");
    if (sub) sub.textContent = "📡 " + (d.address?.city || d.address?.town || d.address?.village || "Location found");
    calcFare();
  } catch (e) {}
}

// ─── HAVERSINE (fallback) ─────────────────────────────────────────────────
function haversineKm(lat1, lng1, lat2, lng2) {
  const R = 6371;
  const dLat = (lat2 - lat1) * Math.PI / 180;
  const dLng = (lng2 - lng1) * Math.PI / 180;
  const a = Math.sin(dLat/2)**2 + Math.cos(lat1*Math.PI/180) * Math.cos(lat2*Math.PI/180) * Math.sin(dLng/2)**2;
  return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1-a));
}

// ─── CALC FARE (OSRM ROUTE) ───────────────────────────────────────────────
async function calcFare() {
  const dropEl   = document.getElementById("drop-input");
  const pickupEl = document.getElementById("pickup-input");
  const v        = state.selectedVehicle;

  // Show immediate estimate even without route
  const showFare = (km, mins) => {
    const perKmAmt = Math.round(km * v.perKm);
    const fare     = Math.round(v.base + perKmAmt);
    document.getElementById("fare-display").textContent = `₹${fare}`;
    document.getElementById("dist-display").textContent = km > 1
      ? `~${km.toFixed(1)} km · ~${mins} mins · Base ₹${v.base} + ₹${perKmAmt}`
      : `Enter pickup & drop to see estimate`;
    const bar = document.getElementById("route-info-bar");
    if (bar && km > 1) {
      bar.style.display = "flex";
      document.getElementById("ri-km").textContent   = km.toFixed(1) + " km";
      document.getElementById("ri-time").textContent = mins + " min";
      document.getElementById("ri-fare").textContent = "₹" + fare;
    }
    state.estimatedFare = fare;
    state.estimatedKm   = km;
  };

  if (!dropEl?.value.trim() || !pickupEl?.value.trim()) {
    // Just show base fare with 0 km
    const fare = v.base;
    document.getElementById("fare-display").textContent = `₹${fare}+`;
    document.getElementById("dist-display").textContent = `Base ₹${v.base} + ₹${v.perKm}/km — Enter drop location`;
    return;
  }

  if (state.userLocation.lat && state.dropLocation?.lat) {
    try {
      const result = await drawRoute(
        state.userLocation.lat, state.userLocation.lng,
        state.dropLocation.lat, state.dropLocation.lng
      );
      const km   = Math.max(1, Math.round(result.km * 10) / 10);
      const mins = result.mins;
      showFare(km, mins);
    } catch (e) {
      const km = Math.max(1, haversineKm(state.userLocation.lat, state.userLocation.lng, state.dropLocation.lat, state.dropLocation.lng) * 1.25);
      showFare(Math.round(km * 10) / 10, Math.ceil(km * 3));
    }
  } else {
    // Estimate with fallback 5km
    showFare(5, 12);
  }
}

// ─── TOAST ────────────────────────────────────────────────────────────────
function toast(msg, duration = 3000) {
  const t = document.getElementById("toast");
  t.textContent = msg;
  t.classList.add("show");
  clearTimeout(toast._timer);
  toast._timer = setTimeout(() => t.classList.remove("show"), duration);
}

// ─── SCREEN MANAGEMENT ───────────────────────────────────────────────────
function showScreen(id) {
  document.querySelectorAll(".screen").forEach(s => s.classList.remove("active"));
  const el = document.getElementById(id);
  if (el) { el.classList.add("active"); window.scrollTo(0, 0); }
  ["user-bottom-nav","driver-bottom-nav","admin-bottom-nav","admin-driver-bottom-nav"].forEach(n => {
    const nav = document.getElementById(n);
    if (nav) nav.style.display = "none";
  });
  if (["screen-user-booking","screen-user-rides","screen-user-profile"].includes(id)) {
    document.getElementById("user-bottom-nav").style.display = "flex";
  } else if (id === "screen-driver") {
    document.getElementById("driver-bottom-nav").style.display = "flex";
  } else if (id === "screen-admin") {
    document.getElementById("admin-bottom-nav").style.display = "flex";
  } else if (id === "screen-admin-driver") {
    document.getElementById("admin-driver-bottom-nav").style.display = "flex";
  }
  // Reset Leaflet maps on screen change so they re-init correctly
  if (id === "screen-user-booking") {
    // Allow map to re-init
    setTimeout(() => {
      if (pickupLeafletMap) { pickupLeafletMap.invalidateSize(); }
    }, 100);
  }
  if (id === "screen-ride-active") {
    setTimeout(() => {
      if (activeRideMap) { activeRideMap.invalidateSize(); }
    }, 100);
  }
}

// ─── NOTIFICATIONS ────────────────────────────────────────────────────────
async function requestNotifPermission() {
  if (!("Notification" in window)) return;
  const perm = await Notification.requestPermission();
  const banner = document.getElementById("notif-banner");
  if (banner) banner.style.display = "none";
  if (perm === "granted") toast("🔔 Notifications enabled!");
}

function sendLocalNotif(title, body) {
  if (Notification.permission === "granted") {
    new Notification(title, { body });
  }
}

// ─── APP OBJECT ───────────────────────────────────────────────────────────
window.App = {
  showScreen,
  requestNotifPermission,

  goUserBooking: function() {
    showScreen("screen-user-booking");
    // Reset active map so it can re-init
    activeRideMap = null;
    driverLiveMarker = null;
    // Delay map init to allow screen render
    setTimeout(() => {
      if (pickupLeafletMap) {
        pickupLeafletMap.invalidateSize();
      } else {
        // Force init map even without GPS
        const lat = state.userLocation.lat || 17.9689;
        const lng = state.userLocation.lng || 79.5941;
        ensurePickupMap(lat, lng);
        if (state.userLocation.lat) updatePickupMap(state.userLocation.lat, state.userLocation.lng);
      }
    }, 200);
    if (state.userProfile.name) document.getElementById("user-name-input").value = state.userProfile.name;
    if (state.userProfile.phone) document.getElementById("user-phone-input").value = state.userProfile.phone;
    if ("Notification" in window && Notification.permission === "default") {
      const banner = document.getElementById("notif-banner");
      if (banner) banner.style.display = "flex";
    }
  },

  showDriverLogin: function() { showScreen("screen-driver-login"); },
  showAdminLogin:  function() { showScreen("screen-admin-login"); },

  setPickupMode: function(mode) {
    state.pickupMode = mode;
    document.getElementById("pm-live").classList.toggle("active", mode === "live");
    document.getElementById("pm-manual").classList.toggle("active", mode === "manual");
    const input = document.getElementById("pickup-input");
    if (mode === "live") {
      input.readOnly = false;
      if (state.userLocation.address) input.value = state.userLocation.address;
      updatePickupMap();
    } else {
      input.readOnly = false;
      input.value = "";
      input.placeholder = "Type your pickup address";
      input.focus();
    }
  },

  pickupInputChanged: async function() {
    if (state.pickupMode !== "manual") return;
    const val    = document.getElementById("pickup-input").value.trim();
    const sugEl  = document.getElementById("pickup-suggestions");
    if (val.length < 3) { sugEl.style.display = "none"; return; }
    try {
      const r = await fetch(`https://nominatim.openstreetmap.org/search?q=${encodeURIComponent(val)}&format=json&limit=5&countrycodes=in`);
      const results = await r.json();
      if (!results.length) { sugEl.style.display = "none"; return; }
      sugEl.style.display = "block";
      sugEl.innerHTML = results.map(p =>
        `<div style="padding:10px 14px;cursor:pointer;border-bottom:1px solid #eee;font-size:14px" onclick="App.selectPickupSuggestion('${p.display_name.replace(/'/g,"\\'")}','${p.lat}','${p.lon}')">📍 ${p.display_name}</div>`
      ).join("");
    } catch (e) {}
  },

  selectPickupSuggestion: function(name, lat, lng) {
    document.getElementById("pickup-input").value = name;
    document.getElementById("pickup-suggestions").style.display = "none";
    state.userLocation.lat     = parseFloat(lat);
    state.userLocation.lng     = parseFloat(lng);
    state.userLocation.address = name;
    updatePickupMap(parseFloat(lat), parseFloat(lng));
    calcFare();
  },

  selectVehicle: function(el, name, perKm, icon) {
    document.querySelectorAll(".vehicle-option").forEach(v => v.classList.remove("selected"));
    el.classList.add("selected");
    state.selectedVehicle = { name, ...VEHICLE_RATES[name] };
    calcFare();
  },

  selectPayment: function(method) {
    state.selectedPayment = method;
    document.querySelectorAll(".payment-opt").forEach(p => p.classList.remove("selected"));
    document.getElementById(`pay-${method}`).classList.add("selected");
  },

  recenterPickup: function() {
    if (state.userLocation.lat) {
      reverseGeocode(state.userLocation.lat, state.userLocation.lng);
      updatePickupMap(state.userLocation.lat, state.userLocation.lng);
    } else {
      toast("📍 Getting your GPS location...");
      startGPS();
    }
  },

  dropInputChanged: async function() {
    const val = document.getElementById("drop-input").value.trim();
    const sug = document.getElementById("drop-suggestions");
    if (val.length < 3) { sug.style.display = "none"; return; }
    try {
      const r = await fetch(`https://nominatim.openstreetmap.org/search?q=${encodeURIComponent(val)}&format=json&limit=5&countrycodes=in`);
      const results = await r.json();
      if (!results.length) { sug.style.display = "none"; return; }
      sug.style.display = "block";
      sug.innerHTML = results.map(p =>
        `<div style="padding:10px 14px;cursor:pointer;border-bottom:1px solid #eee;font-size:14px" onclick="App.selectDropSuggestion('${p.display_name.replace(/'/g,"\\'")}','${p.lat}','${p.lon}')">📍 ${p.display_name}</div>`
      ).join("");
    } catch (e) {}
  },

  selectDropSuggestion: function(name, lat, lng) {
    document.getElementById("drop-input").value = name;
    document.getElementById("drop-suggestions").style.display = "none";
    state.dropLocation = { address: name, lat: parseFloat(lat), lng: parseFloat(lng) };
    calcFare();
  },

  searchDropOnMaps: function() {
    const drop = document.getElementById("drop-input").value;
    if (drop) window.open(`https://maps.google.com?q=${encodeURIComponent(drop)}`, "_blank");
  },

  // ─── BOOK RIDE ──────────────────────────────────────────────────────────
  bookRide: async function() {
    const pickup = document.getElementById("pickup-input").value.trim();
    const drop   = document.getElementById("drop-input").value.trim();
    const name   = document.getElementById("user-name-input").value.trim();
    const phone  = document.getElementById("user-phone-input").value.trim();
    const note   = document.getElementById("user-note").value.trim();

    if (!pickup) return toast("📍 Enter your pickup location");
    if (!drop)   return toast("🏁 Please enter drop location");
    if (!name)   return toast("👤 Please enter your name");
    if (!phone || phone.length < 10) return toast("📞 Please enter a valid 10-digit phone number");

    if (!state.estimatedFare || state.estimatedFare === 0) { await calcFare(); }
    const v    = state.selectedVehicle;
    const fare = state.estimatedFare || (v.base + 5 * v.perKm);
    const km   = state.estimatedKm   || 5;

    const btn = document.getElementById("book-btn");
    btn.innerHTML = '<span class="spinner"></span> Booking...';
    btn.disabled  = true;

    try {
      const rideData = {
        userName: name, userPhone: phone, userNote: note,
        vehicle: v.name,
        vehicleIcon: v.icon,
        pickup, drop,
        pickupLat: state.userLocation.lat || null,
        pickupLng: state.userLocation.lng || null,
        dropLat: state.dropLocation?.lat || null,
        dropLng: state.dropLocation?.lng || null,
        fare: fare,
        estimatedKm: km,
        paymentMethod: state.selectedPayment,
        status: "pending",
        createdAt: new Date().toISOString(),
        driverEmail: null, driverUid: null,
        driverName: null, driverPhone: null,
        rating: null, feedback: null
      };

      const rideRef = await addDoc(collection(db, "rides"), rideData);

      state.currentRideId = rideRef.id;
      state.userProfile   = { name, phone };
      localStorage.setItem("ridego_profile", JSON.stringify(state.userProfile));

      showScreen("screen-searching");
      document.getElementById("search-booking-summary").innerHTML = `
        <div class="card" style="margin:0;text-align:left">
          <p><b>${v.icon} ${v.name}</b></p>
          <p style="font-size:22px;font-weight:900;color:var(--primary)">₹${fare}</p>
          <p style="font-size:13px;color:var(--muted)">📍 ${pickup}</p>
          <p style="font-size:13px;color:var(--muted)">🏁 ${drop}</p>
          <p style="font-size:13px;color:var(--muted)">~${km.toFixed(1)} km • 💳 ${state.selectedPayment.toUpperCase()}</p>
        </div>
      `;
      App.watchRideStatus(rideRef.id, fare, { pickup, drop });
      toast("✅ Ride booked! Finding driver...");
    } catch (err) {
      console.error("Booking error:", err);
      toast("❌ Booking failed: " + (err.message || "Check Firestore rules"));
    }
    btn.innerHTML = "🚀 Book Now";
    btn.disabled  = false;
  },

  // ─── WATCH RIDE STATUS with auto-retry after 60s ─────────────────────────
  watchRideStatus: function(rideId, fare, rideInfo) {
    if (state.activeRideSub) state.activeRideSub();

    let attempt    = 1;
    const MAX_TRIES = 3;
    let retryTimer = null;

    const scheduleRetry = () => {
      retryTimer = setTimeout(async () => {
        if (attempt >= MAX_TRIES) {
          toast("❌ No drivers available. Please try again later.");
          if (state.activeRideSub) state.activeRideSub();
          try { await updateDoc(doc(db, "rides", rideId), { status: "cancelled" }); } catch (_) {}
          showScreen("screen-user-booking");
          return;
        }
        attempt++;
        const stEl = document.getElementById("search-status-text");
        const atEl = document.getElementById("search-attempt-text");
        if (stEl) stEl.textContent = `🔄 Searching again — attempt ${attempt} of ${MAX_TRIES}...`;
        if (atEl) atEl.textContent = `No driver found in 1 min. Retrying...`;
        toast(`🔄 Searching again (${attempt}/${MAX_TRIES})...`);
        scheduleRetry();
      }, 60 * 1000);
    };
    scheduleRetry();

    state.activeRideSub = onSnapshot(doc(db, "rides", rideId), snap => {
      if (!snap.exists()) return;
      const data = snap.data();

      // Update driver live location on active map if screen is open
      if (data.driverLat && data.driverLng &&
          document.getElementById("screen-ride-active")?.classList.contains("active")) {
        updateActiveRideMap(data.driverLat, data.driverLng, data.pickupLat, data.pickupLng, data.dropLat, data.dropLng);
      }

      if (data.status === "accepted" || data.status === "arriving") {
        clearTimeout(retryTimer);
        sendLocalNotif("🏍️ Driver Found!", `${data.driverName} is on the way`);
        showScreen("screen-ride-active");
        App.renderActiveRide(rideId, data, rideInfo);
      } else if (data.status === "completed") {
        clearTimeout(retryTimer);
        sendLocalNotif("✅ Ride Complete", `₹${data.fare} via ${data.paymentMethod}`);
        showScreen("screen-ride-done");
        state.pendingRating = { rideId, driverUid: data.driverUid, driverName: data.driverName };
        document.getElementById("ride-done-summary").innerHTML = `
          <div class="fare-box">
            <div class="fare-label">Total Fare</div>
            <div class="fare-amount">₹${data.fare}</div>
            <div style="font-size:13px;color:var(--muted);margin-top:4px">${(data.paymentMethod||"CASH").toUpperCase()}</div>
          </div>
          <p style="font-size:13px;margin-top:10px">🚗 Driver: <b>${data.driverName || "—"}</b></p>
          <p style="font-size:13px">📍 ${data.pickup} → ${data.drop}</p>
          <p style="font-size:13px">📏 ~${data.estimatedKm?.toFixed(1) || "—"} km</p>
        `;
      } else if (data.status === "cancelled") {
        clearTimeout(retryTimer);
        toast("❌ Ride was cancelled.");
        showScreen("screen-user-booking");
      }
    });
  },

  cancelSearch: async function() {
    if (state.currentRideId) {
      await updateDoc(doc(db, "rides", state.currentRideId), { status: "cancelled" });
    }
    if (state.activeRideSub) state.activeRideSub();
    showScreen("screen-user-booking");
  },

  // ─── RENDER ACTIVE RIDE (Leaflet map) ─────────────────────────────────
  renderActiveRide: function(rideId, data, rideInfo) {
    // Init active map
    const lat = data.driverLat || data.pickupLat;
    const lng = data.driverLng || data.pickupLng;
    if (lat && lng) {
      ensureActiveMap(lat, lng);
      updateActiveRideMap(lat, lng, data.pickupLat, data.pickupLng, data.dropLat, data.dropLng);
    }

    document.getElementById("driver-info-section").innerHTML = `
      <div class="driver-info-card">
        <div style="display:flex;align-items:center;gap:14px">
          <div class="driver-avatar">${data.vehicleIcon || "🚗"}</div>
          <div style="flex:1">
            <div class="d-name">${data.driverName || "Your Driver"}</div>
            <div class="d-detail">${data.vehicle} • ${data.driverVehicleNum || ""}</div>
            <div class="d-rating">★ ${data.driverRating || "New"} • <span class="live-dot"></span>Live</div>
          </div>
          <div style="text-align:right">
            <div style="font-size:22px;font-weight:900;color:var(--primary)">₹${data.fare}</div>
            <div style="font-size:11px;opacity:0.6">${(data.paymentMethod||"cash").toUpperCase()}</div>
          </div>
        </div>
        <div class="contact-row">
          <button class="contact-btn" onclick="window.open('tel:${data.driverPhone}')">📞 Call</button>
          <button class="contact-btn" onclick="window.open('https://wa.me/91${data.driverPhone}')">💬 WhatsApp</button>
          <button class="contact-btn" onclick="App.shareRide('${rideId}')">🔗 Share</button>
        </div>
      </div>
    `;

    document.getElementById("tracking-steps").innerHTML = `
      <div class="tracking-step">
        <div class="step-dot done">✓</div>
        <div class="step-info"><h4>Ride Booked</h4><p>Your booking was confirmed</p></div>
      </div>
      <div class="tracking-step">
        <div class="step-dot done">✓</div>
        <div class="step-info"><h4>Driver Assigned</h4><p>${data.driverName || "Driver"} is coming to you</p></div>
      </div>
      <div class="tracking-step">
        <div class="step-dot active">🏍</div>
        <div class="step-info"><h4>On the Way</h4><p>Driver heading to pickup</p></div>
      </div>
      <div class="tracking-step">
        <div class="step-dot pending">🏁</div>
        <div class="step-info"><h4>Ride in Progress</h4><p>On the way to your destination</p></div>
      </div>
    `;

    document.getElementById("active-ride-actions").innerHTML = `
      <div style="display:flex;gap:8px">
        <button class="btn btn-gray" style="flex:1" onclick="App.cancelActiveRide('${rideId}')">Cancel Ride</button>
        <button class="btn btn-red" style="flex:1;width:auto" onclick="App.triggerSOS()">🆘 SOS</button>
      </div>
      <p style="font-size:12px;color:var(--muted);text-align:center;margin-top:8px">Driver's location updates every 10 seconds</p>
    `;
  },

  cancelActiveRide: async function(rideId) {
    if (!confirm("Cancel this ride?")) return;
    await updateDoc(doc(db, "rides", rideId), { status: "cancelled" });
    if (state.activeRideSub) state.activeRideSub();
    activeRideMap = null;
    toast("Ride cancelled.");
    showScreen("screen-user-booking");
  },

  shareRide: function(rideId) {
    const text = `Track my RideGo ride: ID ${rideId}`;
    if (navigator.share) navigator.share({ title: "RideGo Ride", text });
    else { navigator.clipboard.writeText(text); toast("📋 Ride info copied!"); }
  },

  triggerSOS: function() {
    const emer = JSON.parse(localStorage.getItem("ridego_emergency") || "{}");
    if (emer.phone) window.open(`tel:${emer.phone}`);
    else if (confirm("Call emergency services (112)?")) window.open("tel:112");
  },

  setRating: function(stars) {
    state.currentRating = stars;
    document.getElementById("star-rating")?.querySelectorAll("span").forEach((s, i) => {
      s.textContent = i < stars ? "⭐" : "☆";
    });
  },

  submitRating: async function() {
    if (!state.pendingRating) { App.goUserBooking(); return; }
    const feedback = document.getElementById("ride-feedback")?.value || "";
    const stars    = state.currentRating;
    if (!stars) return toast("Please select a star rating");
    try {
      await updateDoc(doc(db, "rides", state.pendingRating.rideId), { rating: stars, feedback });
      if (state.pendingRating.driverUid) {
        const dRef  = doc(db, "users", state.pendingRating.driverUid);
        const dSnap = await getDoc(dRef);
        if (dSnap.exists()) {
          const d = dSnap.data();
          const totalRatings = (d.totalRatings || 0) + 1;
          const sumRatings   = (d.sumRatings   || 0) + stars;
          await updateDoc(dRef, { totalRatings, sumRatings, avgRating: (sumRatings / totalRatings).toFixed(1) });
        }
      }
      toast("⭐ Thanks for the rating!");
    } catch (e) {}
    App.goUserBooking();
  },

  userNav: function(tab) {
    document.querySelectorAll("#user-bottom-nav .nav-item").forEach(n => n.classList.remove("active"));
    document.getElementById(`unav-${tab}`)?.classList.add("active");
    if (tab === "booking") App.goUserBooking();
    else if (tab === "rides") App.showUserRides();
    else if (tab === "profile") App.showUserProfile();
  },

  showUserRides: async function() {
    showScreen("screen-user-rides");
    document.getElementById("user-rides-list").innerHTML = "<div style='text-align:center;padding:30px;color:var(--muted)'>Loading...</div>";
    const phone = state.userProfile.phone;
    if (!phone) {
      document.getElementById("user-rides-list").innerHTML = "<div class='card' style='text-align:center'>Save your profile to see ride history</div>";
      return;
    }
    try {
      const q    = query(collection(db, "rides"), where("userPhone", "==", phone), orderBy("createdAt", "desc"), limit(20));
      const snap = await getDocs(q);
      if (snap.empty) { document.getElementById("user-rides-list").innerHTML = "<div class='card' style='text-align:center;color:var(--muted)'>No rides found</div>"; return; }
      let html = "";
      snap.forEach(d => {
        const r = d.data();
        html += `<div class="ride-card ${r.status}">
          <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:6px">
            <span>${r.vehicleIcon || "🚗"} <b>${r.vehicle}</b></span>
            <span class="badge badge-${r.status}">${r.status}</span>
          </div>
          <div class="fare">₹${r.fare}</div>
          <div class="route-line"><div class="pickup">📍 ${r.pickup}</div><div class="drop">🏁 ${r.drop}</div></div>
          <p>${new Date(r.createdAt).toLocaleDateString("en-IN",{day:"numeric",month:"short",year:"numeric",hour:"2-digit",minute:"2-digit"})}</p>
          ${r.rating ? `<p>⭐ ${r.rating}/5</p>` : ""}
        </div>`;
      });
      document.getElementById("user-rides-list").innerHTML = html;
    } catch (e) {
      document.getElementById("user-rides-list").innerHTML = "<div class='card' style='text-align:center;color:var(--muted)'>Could not load rides</div>";
    }
  },

  showUserProfile: function() {
    showScreen("screen-user-profile");
    if (state.userProfile.name) {
      document.getElementById("profile-name").textContent = state.userProfile.name;
      document.getElementById("profile-name-input").value = state.userProfile.name;
    }
    if (state.userProfile.phone) document.getElementById("profile-phone-input").value = state.userProfile.phone;
    const emer = JSON.parse(localStorage.getItem("ridego_emergency") || "{}");
    if (emer.name)  document.getElementById("emer-name").value  = emer.name;
    if (emer.phone) document.getElementById("emer-phone").value = emer.phone;
  },

  saveUserProfile: function() {
    const name  = document.getElementById("profile-name-input").value.trim();
    const phone = document.getElementById("profile-phone-input").value.trim();
    if (!name || !phone) return toast("Enter name and phone");
    state.userProfile = { name, phone };
    localStorage.setItem("ridego_profile", JSON.stringify(state.userProfile));
    document.getElementById("profile-name").textContent = name;
    toast("✅ Profile saved!");
  },

  saveEmergencyContact: function() {
    const name  = document.getElementById("emer-name").value.trim();
    const phone = document.getElementById("emer-phone").value.trim();
    if (!name || !phone) return toast("Enter emergency contact details");
    localStorage.setItem("ridego_emergency", JSON.stringify({ name, phone }));
    toast("✅ Emergency contact saved!");
  },

  // ─── DRIVER LOGIN ────────────────────────────────────────────────────────
  driverLogin: async function() {
    const email = document.getElementById("d-login-email").value.trim();
    const pass  = document.getElementById("d-login-pass").value;
    if (!email || !pass) return toast("Enter email and password");
    const btn = document.querySelector("#screen-driver-login .btn-primary");
    btn.innerHTML = '<span class="spinner"></span>';
    btn.disabled  = true;
    try {
      const cred = await signInWithEmailAndPassword(auth, email, pass);
      const snap = await getDoc(doc(db, "users", cred.user.uid));
      if (!snap.exists()) { await signOut(auth); btn.innerHTML="Login"; btn.disabled=false; return toast("❌ Account not found."); }
      const userData = snap.data();
      if (userData.role !== "driver") { await signOut(auth); btn.innerHTML="Login"; btn.disabled=false; return toast("❌ Not a driver account."); }
      state.currentUser = { ...userData, uid: cred.user.uid };
      state.role = "driver";
      App.loadDriverDashboard();
    } catch (err) {
      toast("❌ " + err.message.replace("Firebase: ","").replace(/\(auth\/[^)]+\)/,"").trim());
    }
    btn.innerHTML = "Login";
    btn.disabled  = false;
  },

  // ─── DRIVER SIGNUP (3-day trial — no mandatory docs) ─────────────────
  driverSignup: async function() {
    const name     = document.getElementById("s-name").value.trim();
    const email    = document.getElementById("s-email").value.trim();
    const phone    = document.getElementById("s-phone").value.trim();
    const pass     = document.getElementById("s-pass").value;
    const vehicle  = document.getElementById("s-vehicle").value;
    const vnum     = document.getElementById("s-vnum").value.trim();
    const upi      = document.getElementById("s-upi").value.trim();
    const bankAcc  = document.getElementById("s-bank-acc").value.trim();
    const ifsc     = document.getElementById("s-ifsc").value.trim();
    const bankName = document.getElementById("s-bank-name").value.trim();

    if (!name || !email || !phone || !pass) return toast("Fill all personal details");
    if (pass.length < 8)  return toast("Password must be at least 8 characters");
    if (!vehicle)         return toast("Select vehicle type");
    if (!vnum)            return toast("Enter vehicle number");
    // Documents are NOT required — driver gets 3-day trial

    const btn = document.getElementById("signup-btn");
    btn.innerHTML = '<span class="spinner"></span> Creating account...';
    btn.disabled  = true;

    try {
      const cred       = await createUserWithEmailAndPassword(auth, email, pass);
      const trialUntil = new Date(Date.now() + 3 * 24 * 60 * 60 * 1000).toISOString();

      await setDoc(doc(db, "users", cred.user.uid), {
        uid: cred.user.uid, name, email, phone, role: "driver",
        vehicle, vehicleNum: vnum,
        upiId:       upi      || "",
        bankAccount: bankAcc  || "",
        ifsc:        ifsc     || "",
        bankName:    bankName || "",
        documents:   state.uploadedDocs || {},
        approvalStatus: "trial",
        trialUntil,
        isOnDuty: false, earnings: 0, withdrawn: 0,
        totalRides: 0, totalRatings: 0, sumRatings: 0, avgRating: "New",
        joinedAt: new Date().toISOString()
      });

      state.currentUser = {
        uid: cred.user.uid, name, email, phone, role: "driver",
        vehicle, vehicleNum: vnum, upiId: upi || "",
        approvalStatus: "trial", trialUntil, isOnDuty: false,
        avgRating: "New", totalRides: 0
      };
      state.role = "driver";

      toast("🎉 Account created! Start driving now. Upload documents within 3 days.");
      App.loadDriverDashboard();
    } catch (err) {
      toast("❌ " + err.message.replace("Firebase: ", ""));
    }
    btn.innerHTML = "🚀 Register & Start Driving Now →";
    btn.disabled  = false;
  },

  handleFileUpload: function(docType, input) {
    if (!input.files[0]) return;
    const file = input.files[0];
    if (file.size > 5 * 1024 * 1024) { toast("File too large. Max 5MB."); return; }
    const reader = new FileReader();
    reader.onload = function(e) {
      state.uploadedDocs[docType] = { name: file.name, type: file.type, data: e.target.result.substring(0, 200) + "...[stored]" };
      const statusEl  = document.getElementById(`status-${docType}`);
      const sectionEl = document.getElementById(`kyc-${docType}`);
      if (statusEl)  statusEl.textContent = `✅ ${file.name}`;
      if (sectionEl) sectionEl.classList.add("uploaded");
    };
    reader.readAsDataURL(file);
  },

  // ─── DRIVER DASHBOARD ────────────────────────────────────────────────────
  loadDriverDashboard: function() {
    showScreen("screen-driver");
    const driver = state.currentUser;
    document.getElementById("driver-header-name").textContent   = driver.name || driver.email;
    document.getElementById("driver-header-status").textContent = `${driver.vehicle} • ${driver.vehicleNum || ""}`;

    const now          = new Date();
    const isTrial      = driver.approvalStatus === "trial";
    const isApproved   = driver.approvalStatus === "approved";
    const trialUntil   = driver.trialUntil ? new Date(driver.trialUntil) : null;
    const trialExpired = isTrial && trialUntil && now > trialUntil;
    const daysLeft     = trialUntil ? Math.max(0, Math.ceil((trialUntil - now) / (24 * 3600 * 1000))) : 0;
    const canDrive     = isApproved || (isTrial && !trialExpired);

    const bannerEl = document.getElementById("driver-approval-banner");
    bannerEl.style.display = "block";

    if (isTrial && !trialExpired) {
      bannerEl.innerHTML = `
        <div class="trial-banner" style="margin:10px">
          <h4>⚡ 3-Day Trial Active — ${daysLeft} day${daysLeft !== 1 ? "s" : ""} remaining</h4>
          <p>You're driving on trial. Upload your documents within ${daysLeft} day${daysLeft !== 1 ? "s" : ""} to continue. Licence, RC &amp; Aadhaar required.</p>
          <button class="btn btn-blue btn-sm" style="margin-top:8px" onclick="App.showScreen('screen-driver-signup')">📄 Upload Documents Now</button>
        </div>
      `;
    } else if (trialExpired) {
      bannerEl.innerHTML = `
        <div class="approval-banner">
          <h4>⏱ Trial Period Expired</h4>
          <p>Your 3-day trial has ended. Please upload your documents to continue driving. Admin will approve within 48 hours.</p>
          <button class="btn btn-outline btn-sm" style="margin-top:8px" onclick="App.showScreen('screen-driver-signup')">📄 Upload Documents</button>
        </div>
      `;
    } else if (driver.approvalStatus === "pending") {
      bannerEl.innerHTML = `
        <div class="approval-banner">
          <h4>⏳ Documents Under Review</h4>
          <p>Your documents are being reviewed. Approval within 48 hours.</p>
        </div>
      `;
    } else if (driver.approvalStatus === "rejected") {
      bannerEl.innerHTML = `
        <div class="approval-banner">
          <h4>❌ Application Rejected</h4>
          <p>Your application was rejected. Contact support or re-apply.</p>
          <button class="btn btn-outline btn-sm" style="margin-top:8px" onclick="App.showScreen('screen-driver-signup')">Re-apply</button>
        </div>
      `;
    } else {
      bannerEl.style.display = "none";
    }

    if (canDrive) {
      document.getElementById("duty-toggle-section").style.display = "flex";
      document.getElementById("duty-toggle").checked = driver.isOnDuty || false;
      state.driverDuty = driver.isOnDuty || false;
      App.updateDutyLabel(state.driverDuty);
      App.driverNav("rides");
    } else {
      document.getElementById("duty-toggle-section").style.display = "none";
      document.getElementById("driver-main-content").innerHTML = `
        <div class="card" style="text-align:center;padding:30px">
          <div style="font-size:48px">⏳</div>
          <h3 style="margin:12px 0">Awaiting Approval</h3>
          <p style="color:var(--muted);font-size:14px">Submit your documents to start driving.</p>
          <button class="btn btn-primary" style="margin-top:16px" onclick="App.showScreen('screen-driver-signup')">Upload Documents</button>
        </div>`;
    }
  },

  toggleDuty: async function(isOn) {
    state.driverDuty = isOn;
    await updateDoc(doc(db, "users", state.currentUser.uid), { isOnDuty: isOn });
    App.updateDutyLabel(isOn);
    toast(isOn ? "🟢 You're Online — Ready to accept rides!" : "🔴 You're Offline");
    if (isOn) App.driverNav("rides");
    else document.getElementById("driver-main-content").innerHTML = `<div class="card" style="text-align:center;padding:30px"><div style="font-size:48px">😴</div><h3 style="margin:12px 0">You're Offline</h3><p style="color:var(--muted);font-size:14px">Toggle to go online</p></div>`;
  },

  updateDutyLabel: function(isOn) {
    document.getElementById("duty-label").textContent    = isOn ? "You're Online" : "You're Offline";
    document.getElementById("duty-sublabel").textContent = isOn ? "Accepting rides" : "Tap to go online";
  },

  driverNav: function(tab) {
    document.querySelectorAll("#driver-bottom-nav .nav-item").forEach(n => n.classList.remove("active"));
    document.getElementById(`dnav-${tab}`)?.classList.add("active");
    if (tab === "rides")    App.loadDriverRides();
    else if (tab === "earnings") App.loadDriverEarnings();
    else if (tab === "withdraw") App.loadDriverWithdraw();
    else if (tab === "profile")  App.loadDriverProfile();
  },

  loadDriverRides: function() {
    if (!state.driverDuty) {
      document.getElementById("driver-main-content").innerHTML = `<div class="card" style="text-align:center;padding:30px"><div style="font-size:48px">😴</div><h3 style="margin:12px 0">You're Offline</h3><p style="color:var(--muted);font-size:14px">Go online to accept rides</p></div>`;
      return;
    }
    document.getElementById("driver-main-content").innerHTML = `<div style='text-align:center;padding:30px;color:var(--muted)'><div class='search-ring' style='margin:0 auto 16px'></div>Listening for ride requests...</div>`;
    if (state.driverRidesSub) state.driverRidesSub();
    const q = query(collection(db, "rides"), where("status", "==", "pending"));
    state.driverRidesSub = onSnapshot(q, snap => {
      const rides = [];
      snap.forEach(d => rides.push({ id: d.id, ...d.data() }));
      const myVehicle  = state.currentUser.vehicle;
      const available  = rides.filter(r => !r.driverUid && r.vehicle === myVehicle);
      const myAccepted = rides.filter(r => r.driverUid === state.currentUser.uid &&
                          (r.status === "accepted" || r.status === "arriving"));

      if (!available.length && !myAccepted.length) {
        document.getElementById("driver-main-content").innerHTML = `<div class="card" style="text-align:center;padding:30px"><div style="font-size:48px">🚦</div><h3 style="margin:12px 0">No Pending Rides</h3><p style="color:var(--muted);font-size:14px">New requests will appear here instantly</p></div>`;
        return;
      }

      let html = "";
      if (available.length) html += "<div class='section-label'>Incoming Ride Requests</div>";
      available.forEach(ride => {
        const commission    = Math.round(ride.fare * 0.20);
        const driverEarning = ride.fare - commission;
        html += `<div class="ride-card pending">
          <div style="display:flex;justify-content:space-between;align-items:center">
            <span>${ride.vehicleIcon} <b>${ride.vehicle}</b></span>
            <span class="fare">₹${ride.fare}</span>
          </div>
          <div class="route-line" style="margin:8px 0">
            <div class="pickup">📍 ${ride.pickup}</div>
            <div class="drop">🏁 ${ride.drop}</div>
          </div>
          <p>👤 ${ride.userName} • 📞 ${ride.userPhone}</p>
          <p>📏 ~${ride.estimatedKm?.toFixed(1)} km • You earn: <b style="color:var(--green)">₹${driverEarning}</b></p>
          ${ride.userNote ? `<p style="font-style:italic;color:#666">💬 "${ride.userNote}"</p>` : ""}
          <div style="display:flex;gap:8px;margin-top:10px">
            <button class="btn btn-green btn-sm" onclick="App.acceptRide('${ride.id}')">✅ Accept</button>
            <button class="btn btn-gray btn-sm" onclick="App.declineRide('${ride.id}')">❌ Decline</button>
            <button class="btn btn-sm" style="background:var(--secondary);color:#fff" onclick="window.open('tel:${ride.userPhone}')">📞 Call</button>
          </div>
        </div>`;
      });

      if (myAccepted.length) html += "<div class='section-label'>Your Active Rides</div>";
      myAccepted.forEach(ride => {
        html += `<div class="ride-card accepted">
          <div style="display:flex;justify-content:space-between"><b>Active Ride</b><span class="badge badge-accepted">In Progress</span></div>
          <div class="route-line" style="margin:8px 0">
            <div class="pickup">📍 ${ride.pickup}</div>
            <div class="drop">🏁 ${ride.drop}</div>
          </div>
          <p>👤 ${ride.userName} • 📞 ${ride.userPhone}</p>
          <div style="display:flex;gap:8px;margin-top:10px">
            <button class="btn btn-green btn-sm" onclick="App.completeRide('${ride.id}',${ride.fare})">✅ Complete Ride</button>
            <button class="btn btn-sm" style="background:var(--secondary);color:#fff" onclick="window.open('tel:${ride.userPhone}')">📞 Call</button>
          </div>
        </div>`;
      });

      document.getElementById("driver-main-content").innerHTML = html;
    });
  },

  acceptRide: async function(rideId) {
    try {
      const ref = doc(db, "rides", rideId);
      await runTransaction(db, async t => {
        const ride = await t.get(ref);
        if (!ride.exists() || ride.data().status !== "pending") throw new Error("Ride no longer available");
        t.update(ref, {
          status: "accepted",
          driverEmail:     state.currentUser.email,
          driverUid:       state.currentUser.uid,
          driverName:      state.currentUser.name,
          driverPhone:     state.currentUser.phone,
          driverVehicleNum: state.currentUser.vehicleNum,
          driverRating:    state.currentUser.avgRating || "New",
          driverLat:       state.userLocation.lat,
          driverLng:       state.userLocation.lng,
          acceptedAt:      new Date().toISOString()
        });
      });
      sendLocalNotif("✅ Ride Accepted", "Navigate to pickup location");
      toast("✅ Ride accepted! Head to pickup.");
    } catch (err) { toast("❌ " + err.message); }
  },

  declineRide: function() { toast("Ride skipped."); },

  completeRide: async function(rideId, fare) {
    try {
      await updateDoc(doc(db, "rides", rideId), { status: "completed", completedAt: new Date().toISOString() });
      const commission    = Math.round(fare * 0.20);
      const driverEarning = fare - commission;
      await updateDoc(doc(db, "users", state.currentUser.uid), { earnings: increment(driverEarning), totalRides: increment(1) });
      toast(`🎉 Ride complete! ₹${driverEarning} added (after 20% platform fee).`);
    } catch (err) { toast("❌ " + err.message); }
  },

  loadDriverEarnings: async function() {
    const content = document.getElementById("driver-main-content");
    content.innerHTML = "<div style='text-align:center;padding:30px;color:var(--muted)'>Loading...</div>";
    const q    = query(collection(db, "rides"), where("driverUid", "==", state.currentUser.uid), where("status", "==", "completed"));
    const snap = await getDocs(q);
    let total  = 0, html = "";
    snap.forEach(d => {
      const data          = d.data();
      const driverEarning = Math.round(data.fare * 0.80);
      total += driverEarning;
      html  += `<div class="ride-card completed">
        <div style="display:flex;justify-content:space-between"><span>${data.vehicleIcon || "🚗"} ${data.vehicle}</span><span class="fare" style="font-size:16px">₹${driverEarning}</span></div>
        <div class="route-line" style="margin:6px 0"><div class="pickup">📍 ${data.pickup}</div><div class="drop">🏁 ${data.drop}</div></div>
        <p style="font-size:12px;color:var(--muted)">${data.completedAt ? new Date(data.completedAt).toLocaleDateString("en-IN",{day:"numeric",month:"short",hour:"2-digit",minute:"2-digit"}) : ""}</p>
        ${data.rating ? `<p style="font-size:13px">⭐ ${data.rating}/5</p>` : ""}
      </div>`;
    });
    const wq      = query(collection(db, "withdrawals"), where("driverUid", "==", state.currentUser.uid), where("wstatus", "==", "approved"));
    const wSnap   = await getDocs(wq);
    let withdrawn = 0;
    wSnap.forEach(d => { withdrawn += d.data().amount || 0; });
    content.innerHTML = `
      <div class="earnings-grid">
        <div class="earnings-item"><div class="amount">₹${total}</div><div class="label">Total Earned</div></div>
        <div class="earnings-item"><div class="amount">₹${total - withdrawn}</div><div class="label">Available</div></div>
        <div class="earnings-item"><div class="amount">${snap.size}</div><div class="label">Rides Done</div></div>
        <div class="earnings-item"><div class="amount">₹${withdrawn}</div><div class="label">Withdrawn</div></div>
      </div>
      <div class="section-label">Ride History</div>
      ${html || "<div class='card' style='text-align:center;color:var(--muted)'>No completed rides yet</div>"}
    `;
  },

  loadDriverWithdraw: async function() {
    const content    = document.getElementById("driver-main-content");
    content.innerHTML = "<div style='text-align:center;padding:30px;color:var(--muted)'>Loading...</div>";
    const driverSnap  = await getDoc(doc(db, "users", state.currentUser.uid));
    const driver      = driverSnap.data();
    const q           = query(collection(db, "rides"), where("driverUid", "==", state.currentUser.uid), where("status", "==", "completed"));
    const snap        = await getDocs(q);
    let totalEarned   = 0;
    snap.forEach(d => { totalEarned += Math.round(d.data().fare * 0.80); });
    const wq          = query(collection(db, "withdrawals"), where("driverUid", "==", state.currentUser.uid), where("wstatus", "==", "approved"));
    const wSnap       = await getDocs(wq);
    let withdrawn     = 0;
    wSnap.forEach(d => { withdrawn += d.data().amount || 0; });
    const available   = totalEarned - withdrawn;
    const allWq       = query(collection(db, "withdrawals"), where("driverUid", "==", state.currentUser.uid), orderBy("requestedAt", "desc"));
    const allW        = await getDocs(allWq);
    let wHistory      = "";
    allW.forEach(d => {
      const w = d.data();
      wHistory += `<div class="ride-card" style="margin:8px 10px">
        <div style="display:flex;justify-content:space-between"><span style="font-size:16px;font-weight:800">₹${w.amount}</span><span class="badge badge-${w.wstatus}">${w.wstatus}</span></div>
        <p>UPI: ${w.upiId}</p><p style="font-size:12px;color:var(--muted)">${w.requestedAt ? new Date(w.requestedAt).toLocaleDateString("en-IN") : ""}</p>
      </div>`;
    });
    content.innerHTML = `
      <div class="card" style="background:linear-gradient(135deg,var(--secondary),var(--accent));color:#fff">
        <div style="font-size:13px;opacity:0.7">Available Balance</div>
        <div style="font-size:34px;font-weight:900;margin:4px 0">₹${available}</div>
        <div style="font-size:12px;opacity:0.6">Earned: ₹${totalEarned} • Withdrawn: ₹${withdrawn}</div>
      </div>
      <div class="card">
        <div class="card-title">Request Withdrawal</div>
        <label>UPI ID</label>
        <input id="w-upi" value="${driver.upiId || ""}" placeholder="yourname@upi">
        <label>Amount (₹)</label>
        <input id="w-amount" type="number" placeholder="Min ₹100" max="${available}">
        <p style="font-size:12px;color:var(--muted)">Available: ₹${available} • Min withdrawal: ₹100</p>
        <button class="btn btn-primary" onclick="App.requestWithdrawal(${available})">📤 Request Withdrawal</button>
      </div>
      <div class="section-label">Withdrawal History</div>
      ${wHistory || "<div style='text-align:center;padding:20px;color:var(--muted)'>No withdrawals yet</div>"}
    `;
  },

  requestWithdrawal: async function(available) {
    const amount = parseInt(document.getElementById("w-amount").value);
    const upi    = document.getElementById("w-upi").value.trim();
    if (!amount || amount < 100) return toast("Minimum withdrawal is ₹100");
    if (amount > available)      return toast("Exceeds available balance ₹" + available);
    if (!upi)                    return toast("Enter your UPI ID");
    try {
      await addDoc(collection(db, "withdrawals"), {
        driverEmail: state.currentUser.email, driverUid: state.currentUser.uid,
        driverName: state.currentUser.name, upiId: upi, amount, wstatus: "pending",
        requestedAt: new Date().toISOString()
      });
      await updateDoc(doc(db, "users", state.currentUser.uid), { upiId: upi });
      toast(`✅ Withdrawal request of ₹${amount} submitted!`);
      App.loadDriverWithdraw();
    } catch (err) { toast("❌ " + err.message); }
  },

  loadDriverProfile: async function() {
    const content = document.getElementById("driver-main-content");
    const driver  = state.currentUser;
    const now     = new Date();
    const isTrial = driver.approvalStatus === "trial";
    const trialUntil = driver.trialUntil ? new Date(driver.trialUntil) : null;
    const daysLeft   = trialUntil ? Math.max(0, Math.ceil((trialUntil - now) / (24 * 3600 * 1000))) : 0;
    content.innerHTML = `
      <div class="card" style="text-align:center">
        <div style="font-size:56px">🏍️</div>
        <h3 style="margin:10px 0;font-size:20px;font-weight:800">${driver.name || driver.email}</h3>
        <p style="color:var(--muted)">${driver.vehicle} • ${driver.vehicleNum || ""}</p>
        <p style="margin-top:6px">⭐ ${driver.avgRating || "New"} • ${driver.totalRides || 0} rides</p>
        <span class="badge badge-${driver.approvalStatus}">${driver.approvalStatus}</span>
        ${isTrial ? `<p style="margin-top:8px;font-size:13px;color:#1565C0;font-weight:700">⏱ ${daysLeft} trial day${daysLeft !== 1 ? "s" : ""} left — upload docs to continue</p>` : ""}
      </div>
      <div class="card">
        <div class="card-title">Account Details</div>
        <p><b>Email:</b> ${driver.email}</p>
        <p style="margin-top:8px"><b>Phone:</b> ${driver.phone}</p>
        <p style="margin-top:8px"><b>UPI:</b> ${driver.upiId || "Not set"}</p>
        <p style="margin-top:8px"><b>Joined:</b> ${driver.joinedAt ? new Date(driver.joinedAt).toLocaleDateString("en-IN") : "—"}</p>
      </div>
      ${isTrial ? `<div style="padding:0 10px"><button class="btn btn-blue" onclick="App.showScreen('screen-driver-signup')">📄 Upload KYC Documents</button></div>` : ""}
      <div style="padding:10px">
        <button class="btn btn-gray" onclick="App.driverLogout()">🚪 Logout</button>
      </div>
    `;
  },

  driverLogout: async function() {
    if (state.driverRidesSub) state.driverRidesSub();
    await signOut(auth);
    state.currentUser = null; state.role = null;
    showScreen("screen-landing");
  },

  // ─── ADMIN LOGIN ─────────────────────────────────────────────────────────
  adminLogin: async function() {
    const email = document.getElementById("a-login-email").value.trim();
    const pass  = document.getElementById("a-login-pass").value;
    if (!email || !pass) return toast("Enter email and password");

    const btn = document.getElementById("admin-login-btn");
    btn.innerHTML = '<span class="spinner"></span> Logging in...';
    btn.disabled  = true;

    try {
      const cred = await signInWithEmailAndPassword(auth, email, pass);

      if (email.toLowerCase() === ADMIN_EMAIL.toLowerCase()) {
        // Admin email — upsert Firestore record
        const userRef = doc(db, "users", cred.user.uid);
        try {
          const snap = await getDoc(userRef);
          if (!snap.exists()) {
            await setDoc(userRef, {
              uid: cred.user.uid, email, name: "Admin", role: "admin",
              createdAt: new Date().toISOString()
            });
          } else {
            // Ensure role is admin
            await updateDoc(userRef, { role: "admin" });
          }
        } catch (fsErr) {
          console.warn("Admin Firestore upsert warning:", fsErr.message);
          // Continue anyway — role is set in state
        }
        state.currentUser = { uid: cred.user.uid, email, name: "Admin", role: "admin" };
        state.role = "admin";
        App.loadAdminDashboard();
        return;
      }

      // Non-admin email — check Firestore role
      const snap = await getDoc(doc(db, "users", cred.user.uid));
      if (!snap.exists()) { await signOut(auth); btn.innerHTML = "Login as Admin"; btn.disabled = false; return toast("❌ Account not found."); }
      const userData = snap.data();
      if (userData.role !== "admin") { await signOut(auth); btn.innerHTML = "Login as Admin"; btn.disabled = false; return toast("❌ Not an admin account."); }
      state.currentUser = { ...userData, uid: cred.user.uid };
      state.role = "admin";
      App.loadAdminDashboard();
    } catch (err) {
      let msg = err.message.replace("Firebase: ", "").replace(/\(auth\/[^)]+\)/, "").trim();
      if (err.code === "auth/wrong-password" || err.code === "auth/invalid-credential" || err.code === "auth/user-not-found")
        msg = "Invalid email or password.";
      else if (err.code === "auth/too-many-requests")
        msg = "Too many attempts. Try again later.";
      toast("❌ " + msg);
    }
    btn.innerHTML = "Login as Admin";
    btn.disabled  = false;
  },

  loadAdminDashboard: function() {
    showScreen("screen-admin");
    App.refreshAdminStats();
    App.adminTab("rides");
    document.getElementById("admin-bottom-nav").style.display = "flex";
  },

  refreshAdminStats: async function() {
    try {
      const [ridesSnap, driversSnap, pendingRides] = await Promise.all([
        getDocs(collection(db, "rides")),
        getDocs(query(collection(db, "users"), where("role", "==", "driver"))),
        getDocs(query(collection(db, "rides"), where("status", "==", "pending")))
      ]);
      let revenue = 0;
      ridesSnap.forEach(d => { if (d.data().status === "completed") revenue += Math.round(d.data().fare * 0.20); });
      document.getElementById("admin-stats-grid").innerHTML = `
        <div class="stat-card"><div class="stat-num">${ridesSnap.size}</div><div class="stat-label">Total Rides</div></div>
        <div class="stat-card"><div class="stat-num">${driversSnap.size}</div><div class="stat-label">Drivers</div></div>
        <div class="stat-card"><div class="stat-num" style="color:var(--yellow)">${pendingRides.size}</div><div class="stat-label">Pending</div></div>
        <div class="stat-card"><div class="stat-num" style="color:var(--green)">₹${revenue}</div><div class="stat-label">Revenue (20%)</div></div>
      `;
    } catch (e) {}
  },

  adminTab: function(tab) {
    document.querySelectorAll("#admin-tabs .tab-btn").forEach(b => b.classList.remove("active"));
    document.querySelectorAll("#admin-tabs .tab-btn").forEach(b => {
      if (b.textContent.toLowerCase().includes(tab.substring(0,4))) b.classList.add("active");
    });
    if (tab === "rides")       App.loadAdminRides();
    else if (tab === "kyc")    App.loadAdminKYC();
    else if (tab === "drivers") App.loadAdminDrivers();
    else if (tab === "withdrawals") App.loadAdminWithdrawals();
    else if (tab === "analytics")   App.loadAdminAnalytics();
  },

  loadAdminRides: async function() {
    const content = document.getElementById("admin-content");
    content.innerHTML = "<div style='text-align:center;padding:20px;color:var(--muted)'>Loading rides...</div>";
    try {
      const q    = query(collection(db, "rides"), orderBy("createdAt", "desc"), limit(50));
      const snap = await getDocs(q);
      if (snap.empty) { content.innerHTML = "<div class='card' style='text-align:center'>No rides yet</div>"; return; }
      let html = "";
      snap.forEach(d => {
        const r = d.data();
        html += `<div class="ride-card ${r.status}">
          <div style="display:flex;justify-content:space-between;align-items:center">
            <span>${r.vehicleIcon || "🚗"} <b>${r.vehicle}</b></span>
            <span class="badge badge-${r.status}">${r.status}</span>
          </div>
          <div class="fare" style="font-size:16px">₹${r.fare}</div>
          <div class="route-line" style="margin:6px 0"><div class="pickup">📍 ${r.pickup}</div><div class="drop">🏁 ${r.drop}</div></div>
          <p>👤 ${r.userName} • ${r.userPhone}</p>
          ${r.driverName ? `<p>🏍️ ${r.driverName}</p>` : ""}
          <p style="font-size:12px;color:var(--muted)">${new Date(r.createdAt).toLocaleDateString("en-IN",{day:"numeric",month:"short",hour:"2-digit",minute:"2-digit"})}</p>
          ${r.status === "pending" ? `<button class="btn btn-red btn-sm" style="margin-top:8px" onclick="App.adminCancelRide('${d.id}')">Cancel Ride</button>` : ""}
        </div>`;
      });
      content.innerHTML = html;
    } catch (e) { content.innerHTML = `<div class='card' style='text-align:center;color:var(--red)'>Error loading rides: ${e.message}</div>`; }
  },

  adminCancelRide: async function(id) {
    if (!confirm("Cancel this ride?")) return;
    await updateDoc(doc(db, "rides", id), { status: "cancelled" });
    toast("Ride cancelled."); App.loadAdminRides();
  },

  // ─── KYC: Show pending + trial drivers ─────────────────────────────────
  loadAdminKYC: async function() {
    const content = document.getElementById("admin-content");
    content.innerHTML = "<div style='text-align:center;padding:20px;color:var(--muted)'>Loading KYC...</div>";
    try {
      const [pendingSnap, trialSnap] = await Promise.all([
        getDocs(query(collection(db, "users"), where("role","==","driver"), where("approvalStatus","==","pending"))),
        getDocs(query(collection(db, "users"), where("role","==","driver"), where("approvalStatus","==","trial")))
      ]);

      let html = "";

      if (!pendingSnap.empty) {
        html += "<div class='section-label'>Documents Submitted — Pending Approval</div>";
        pendingSnap.forEach(d => {
          const dr = d.data();
          html += `<div class="card">
            <div style="display:flex;justify-content:space-between;align-items:center">
              <div><div style="font-size:16px;font-weight:800">${dr.name}</div><div style="font-size:13px;color:var(--muted)">${dr.email} • ${dr.phone}</div></div>
              <span class="badge badge-review">Pending</span>
            </div>
            <p style="margin-top:8px"><b>Vehicle:</b> ${dr.vehicle} — ${dr.vehicleNum}</p>
            <p><b>Joined:</b> ${dr.joinedAt ? new Date(dr.joinedAt).toLocaleDateString("en-IN") : "—"}</p>
            <div style="display:flex;gap:8px;margin-top:12px">
              <button class="btn btn-green btn-sm" onclick="App.approveDriver('${d.id}')">✅ Approve</button>
              <button class="btn btn-red btn-sm" onclick="App.rejectDriver('${d.id}')">❌ Reject</button>
            </div>
          </div>`;
        });
      }

      if (!trialSnap.empty) {
        html += "<div class='section-label'>On Trial — Documents Not Yet Submitted</div>";
        trialSnap.forEach(d => {
          const dr       = d.data();
          const now      = new Date();
          const until    = dr.trialUntil ? new Date(dr.trialUntil) : null;
          const daysLeft = until ? Math.max(0, Math.ceil((until - now) / (24 * 3600 * 1000))) : 0;
          const expired  = until && now > until;
          html += `<div class="card" style="border-left:4px solid ${expired ? 'var(--red)' : 'var(--blue)'}">
            <div style="display:flex;justify-content:space-between;align-items:center">
              <div><div style="font-size:16px;font-weight:800">${dr.name}</div><div style="font-size:13px;color:var(--muted)">${dr.email}</div></div>
              <span class="badge badge-trial">${expired ? "Trial Expired" : `${daysLeft}d left`}</span>
            </div>
            <p style="margin-top:8px"><b>Vehicle:</b> ${dr.vehicle} — ${dr.vehicleNum}</p>
            <p><b>Joined:</b> ${dr.joinedAt ? new Date(dr.joinedAt).toLocaleDateString("en-IN") : "—"}</p>
            <div style="display:flex;gap:8px;margin-top:12px">
              <button class="btn btn-green btn-sm" onclick="App.approveDriver('${d.id}')">✅ Approve Manually</button>
              <button class="btn btn-red btn-sm" onclick="App.rejectDriver('${d.id}')">❌ Reject</button>
            </div>
          </div>`;
        });
      }

      if (!html) {
        html = "<div class='card' style='text-align:center;padding:30px'>✅ No KYC applications pending</div>";
      }
      content.innerHTML = html;
    } catch (e) { content.innerHTML = `<div class='card' style='text-align:center;color:var(--red)'>Error: ${e.message}</div>`; }
  },

  approveDriver: async function(uid) {
    await updateDoc(doc(db, "users", uid), { approvalStatus: "approved" });
    toast("✅ Driver approved!"); App.loadAdminKYC(); App.refreshAdminStats();
  },

  rejectDriver: async function(uid) {
    await updateDoc(doc(db, "users", uid), { approvalStatus: "rejected" });
    toast("Driver rejected."); App.loadAdminKYC();
  },

  loadAdminDrivers: async function() {
    const content = document.getElementById("admin-content");
    content.innerHTML = "<div style='text-align:center;padding:20px;color:var(--muted)'>Loading...</div>";
    try {
      const snap = await getDocs(query(collection(db, "users"), where("role","==","driver")));
      if (snap.empty) { content.innerHTML = "<div class='card' style='text-align:center'>No drivers registered</div>"; return; }
      let html = "";
      snap.forEach(d => {
        const dr  = d.data();
        const now = new Date();
        const until = dr.trialUntil ? new Date(dr.trialUntil) : null;
        const daysLeft = until ? Math.max(0, Math.ceil((until - now) / (24 * 3600 * 1000))) : 0;
        html += `<div class="card">
          <div style="display:flex;justify-content:space-between;align-items:center">
            <div><div style="font-size:16px;font-weight:800">${dr.name}</div><div style="font-size:13px;color:var(--muted)">${dr.phone}</div></div>
            <span class="badge badge-${dr.approvalStatus}">${dr.approvalStatus}${dr.approvalStatus === "trial" ? ` (${daysLeft}d)` : ""}</span>
          </div>
          <p style="margin-top:6px">${dr.vehicle} • ${dr.vehicleNum || "—"}</p>
          <p>⭐ ${dr.avgRating || "New"} • ${dr.totalRides || 0} rides • ${dr.isOnDuty ? "🟢 Online" : "🔴 Offline"}</p>
          <p>Earnings: ₹${dr.earnings || 0}</p>
          <div style="display:flex;gap:8px;margin-top:8px;flex-wrap:wrap">
            ${dr.approvalStatus !== "approved" ? `<button class="btn btn-green btn-sm" onclick="App.approveDriver('${d.id}')">✅ Approve</button>` : ""}
            <button class="btn btn-red btn-sm" onclick="App.rejectDriver('${d.id}')">❌ Reject</button>
          </div>
        </div>`;
      });
      content.innerHTML = html;
    } catch (e) { content.innerHTML = `<div class='card' style='text-align:center;color:var(--red)'>Error: ${e.message}</div>`; }
  },

  loadAdminWithdrawals: async function() {
    const content = document.getElementById("admin-content");
    content.innerHTML = "<div style='text-align:center;padding:20px;color:var(--muted)'>Loading...</div>";
    try {
      const snap = await getDocs(query(collection(db, "withdrawals"), orderBy("requestedAt", "desc")));
      if (snap.empty) { content.innerHTML = "<div class='card' style='text-align:center'>No withdrawal requests</div>"; return; }
      let html = "";
      snap.forEach(d => {
        const w = d.data();
        html += `<div class="ride-card ${w.wstatus === "approved" ? "completed" : w.wstatus === "rejected" ? "cancelled" : "pending"}">
          <div style="display:flex;justify-content:space-between"><b style="font-size:18px">₹${w.amount}</b><span class="badge badge-${w.wstatus}">${w.wstatus}</span></div>
          <p>${w.driverName} • ${w.driverEmail}</p>
          <p>UPI: <b>${w.upiId}</b></p>
          <p style="font-size:12px;color:var(--muted)">${w.requestedAt ? new Date(w.requestedAt).toLocaleDateString("en-IN") : ""}</p>
          ${w.wstatus === "pending" ? `
            <div style="display:flex;gap:8px;margin-top:10px">
              <button class="btn btn-green btn-sm" onclick="App.processWithdrawal('${d.id}','approved')">✅ Approve &amp; Pay</button>
              <button class="btn btn-red btn-sm" onclick="App.processWithdrawal('${d.id}','rejected')">❌ Reject</button>
            </div>` : ""}
        </div>`;
      });
      content.innerHTML = html;
    } catch (e) { content.innerHTML = `<div class='card' style='text-align:center;color:var(--red)'>Error: ${e.message}</div>`; }
  },

  processWithdrawal: async function(id, status) {
    if (status === "approved") {
      if (!confirm("Confirm payment to driver? Make sure UPI transfer is done first.")) return;
    }
    await updateDoc(doc(db, "withdrawals", id), { wstatus: status, processedAt: new Date().toISOString() });
    toast(status === "approved" ? "✅ Withdrawal approved!" : "Withdrawal rejected.");
    App.loadAdminWithdrawals(); App.refreshAdminStats();
  },

  loadAdminAnalytics: async function() {
    const content = document.getElementById("admin-content");
    content.innerHTML = "<div style='text-align:center;padding:20px;color:var(--muted)'>Loading analytics...</div>";
    try {
      const ridesSnap   = await getDocs(collection(db, "rides"));
      const driversSnap = await getDocs(query(collection(db, "users"), where("role","==","driver")));
      let stats = { pending: 0, accepted: 0, completed: 0, cancelled: 0, totalRevenue: 0, vehicles: {} };
      ridesSnap.forEach(d => {
        const r = d.data();
        if (stats[r.status] !== undefined) stats[r.status]++;
        if (r.status === "completed") stats.totalRevenue += Math.round(r.fare * 0.20);
        if (!stats.vehicles[r.vehicle]) stats.vehicles[r.vehicle] = 0;
        stats.vehicles[r.vehicle]++;
      });
      let driverStats = { approved: 0, trial: 0, pending: 0, online: 0 };
      driversSnap.forEach(d => {
        const u = d.data();
        if (u.approvalStatus === "approved") driverStats.approved++;
        else if (u.approvalStatus === "trial") driverStats.trial++;
        else if (u.approvalStatus === "pending") driverStats.pending++;
        if (u.isOnDuty) driverStats.online++;
      });
      let vehicleHtml = Object.entries(stats.vehicles).map(([v, c]) =>
        `<div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span style="font-weight:700">${v}</span><span style="color:var(--primary);font-weight:800">${c} rides</span></div>`
      ).join("");
      content.innerHTML = `
        <div class="card">
          <div class="card-title">📊 Ride Statistics</div>
          <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span>Total Rides</span><b>${ridesSnap.size}</b></div>
          <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span>✅ Completed</span><b style="color:var(--green)">${stats.completed}</b></div>
          <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span>⏳ Pending</span><b style="color:var(--yellow)">${stats.pending}</b></div>
          <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span>❌ Cancelled</span><b style="color:var(--red)">${stats.cancelled}</b></div>
          <div style="display:flex;justify-content:space-between;padding:8px 0"><span>💰 Platform Revenue (20%)</span><b style="color:var(--primary)">₹${stats.totalRevenue}</b></div>
        </div>
        <div class="card"><div class="card-title">🏍️ Vehicle Breakdown</div>${vehicleHtml || "<p style='color:var(--muted)'>No data</p>"}</div>
        <div class="card">
          <div class="card-title">👥 Driver Stats</div>
          <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span>Total</span><b>${driversSnap.size}</b></div>
          <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span>✅ Approved</span><b style="color:var(--green)">${driverStats.approved}</b></div>
          <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span>⚡ On Trial</span><b style="color:var(--blue)">${driverStats.trial}</b></div>
          <div style="display:flex;justify-content:space-between;padding:8px 0;border-bottom:1px solid var(--border)"><span>⏳ Pending KYC</span><b style="color:var(--yellow)">${driverStats.pending}</b></div>
          <div style="display:flex;justify-content:space-between;padding:8px 0"><span>🟢 Online Now</span><b style="color:var(--green)">${driverStats.online}</b></div>
        </div>
      `;
    } catch (e) { content.innerHTML = `<div class='card' style='text-align:center;color:var(--red)'>Error loading analytics: ${e.message}</div>`; }
  },

  adminLogout: async function() {
    if (unsubAdmin) unsubAdmin();
    await signOut(auth);
    state.currentUser = null; state.role = null;
    document.getElementById("admin-bottom-nav").style.display = "none";
    showScreen("screen-landing");
  },

  // ─── ADMIN AS DRIVER ─────────────────────────────────────────────────────
  adminSwitchToDriver: function() {
    showScreen("screen-admin-driver");
    document.getElementById("admin-driver-content").innerHTML = `
      <div class="card" style="text-align:center;padding:30px">
        <div style="font-size:48px">🟢</div>
        <h3 style="margin:12px 0">Ready to Drive</h3>
        <p style="color:var(--muted);font-size:14px">Toggle duty above to start accepting rides.<br>As admin, you earn 100% — no commission deducted.</p>
      </div>
    `;
    state.adminDriverDuty = false;
    document.getElementById("admin-duty-toggle").checked    = false;
    document.getElementById("admin-duty-label").textContent    = "Go Online";
    document.getElementById("admin-duty-sublabel").textContent = "Tap to accept rides";
  },

  exitAdminDriverMode: function() {
    if (state.adminDriverRidesSub) state.adminDriverRidesSub();
    state.adminDriverDuty = false;
    showScreen("screen-admin");
    document.getElementById("admin-bottom-nav").style.display = "flex";
  },

  exitAdminDriverMode2: function() {
    showScreen("screen-admin");
    document.getElementById("admin-bottom-nav").style.display = "flex";
  },

  adminDriverToggleDuty: function(isOn) {
    state.adminDriverDuty = isOn;
    document.getElementById("admin-duty-label").textContent    = isOn ? "You're Online" : "You're Offline";
    document.getElementById("admin-duty-sublabel").textContent = isOn ? "Accepting rides" : "Tap to go online";
    if (isOn) App.adminDriverNav("rides");
    else {
      document.getElementById("admin-driver-content").innerHTML = `<div class="card" style="text-align:center;padding:30px"><div style="font-size:48px">😴</div><h3 style="margin:12px 0">You're Offline</h3></div>`;
      if (state.adminDriverRidesSub) state.adminDriverRidesSub();
    }
    toast(isOn ? "🟢 Online — watching for rides!" : "🔴 Offline");
  },

  adminDriverNav: function(tab) {
    document.querySelectorAll("#admin-driver-bottom-nav .nav-item").forEach(n => n.classList.remove("active"));
    document.getElementById(`adnav-${tab}`)?.classList.add("active");
    if (tab === "rides")    App.adminDriverLoadRides();
    else if (tab === "earnings") App.adminDriverLoadEarnings();
  },

  adminDriverLoadRides: function() {
    if (!state.adminDriverDuty) {
      document.getElementById("admin-driver-content").innerHTML = `<div class="card" style="text-align:center;padding:30px"><div style="font-size:48px">😴</div><h3 style="margin:12px 0">Go Online</h3><p style="color:var(--muted)">Toggle duty to start</p></div>`;
      return;
    }
    document.getElementById("admin-driver-content").innerHTML = `<div style='text-align:center;padding:30px;color:var(--muted)'><div class='search-ring' style='margin:0 auto 16px'></div>Listening for ride requests...</div>`;
    if (state.adminDriverRidesSub) state.adminDriverRidesSub();
    const q = query(collection(db, "rides"), where("status","==","pending"));
    state.adminDriverRidesSub = onSnapshot(q, snap => {
      const rides     = [];
      snap.forEach(d => rides.push({ id: d.id, ...d.data() }));
      const available = rides.filter(r => !r.driverUid);
      if (!available.length) {
        document.getElementById("admin-driver-content").innerHTML = `<div class="card" style="text-align:center;padding:30px"><div style="font-size:48px">🚦</div><h3 style="margin:12px 0">No Pending Rides</h3><p style="color:var(--muted)">Waiting for new requests...</p></div>`;
        return;
      }
      let html = "<div class='section-label'>Incoming Requests</div>";
      available.forEach(ride => {
        html += `<div class="ride-card pending">
          <div style="display:flex;justify-content:space-between"><span>${ride.vehicleIcon} <b>${ride.vehicle}</b></span><span class="fare">₹${ride.fare}</span></div>
          <div class="route-line" style="margin:8px 0"><div class="pickup">📍 ${ride.pickup}</div><div class="drop">🏁 ${ride.drop}</div></div>
          <p>👤 ${ride.userName} • 📞 ${ride.userPhone}</p>
          <p>📏 ~${ride.estimatedKm?.toFixed(1)} km • <b style="color:var(--green)">You earn: ₹${ride.fare} (full)</b></p>
          <div style="display:flex;gap:8px;margin-top:10px">
            <button class="btn btn-green btn-sm" onclick="App.adminAcceptRide('${ride.id}','${ride.fare}')">✅ Accept</button>
            <button class="btn btn-sm" style="background:var(--secondary);color:#fff" onclick="window.open('tel:${ride.userPhone}')">📞 Call</button>
          </div>
        </div>`;
      });
      document.getElementById("admin-driver-content").innerHTML = html;
    });
  },

  adminAcceptRide: async function(rideId, fare) {
    try {
      const ref = doc(db, "rides", rideId);
      await runTransaction(db, async t => {
        const ride = await t.get(ref);
        if (!ride.exists() || ride.data().status !== "pending") throw new Error("Ride no longer available");
        t.update(ref, {
          status: "accepted",
          driverEmail: ADMIN_EMAIL,
          driverUid: "admin",
          driverName: "Admin Driver",
          driverPhone: "9110563921",
          driverVehicleNum: "ADMIN00",
          driverRating: "5.0",
          driverLat: state.userLocation.lat,
          driverLng: state.userLocation.lng,
          acceptedAt: new Date().toISOString()
        });
      });
      toast("✅ Ride accepted (Admin mode)!");
    } catch (err) { toast("❌ " + err.message); }
  },

  adminDriverLoadEarnings: function() {
    document.getElementById("admin-driver-content").innerHTML = `
      <div class="free-badge" style="margin:10px">
        <div class="fb-icon">🎫</div>
        <div><h4>Admin Earnings</h4><p>As admin driver, you earn 100% of fare — no deductions</p></div>
      </div>
      <div class="card" style="text-align:center;padding:30px"><p style="color:var(--muted)">View detailed earnings in Admin Panel → Analytics</p></div>
    `;
  },

  forgotPassword: async function(role) {
    const emailEl = document.getElementById(role === "driver" ? "d-login-email" : "a-login-email");
    const email   = emailEl?.value.trim();
    if (!email) return toast("Enter your email first");
    try {
      await sendPasswordResetEmail(auth, email);
      toast("📧 Password reset email sent!");
    } catch (err) { toast("❌ " + err.message.replace("Firebase: ", "")); }
  }
};

// ─── AUTO-LOGIN (persist session) ─────────────────────────────────────────
auth.onAuthStateChanged(async user => {
  if (!user) return;
  try {
    if (user.email?.toLowerCase() === ADMIN_EMAIL.toLowerCase()) {
      const userRef = doc(db, "users", user.uid);
      let snap;
      try {
        snap = await getDoc(userRef);
        if (!snap.exists()) {
          await setDoc(userRef, { uid: user.uid, email: user.email, name: "Admin", role: "admin", createdAt: new Date().toISOString() });
        }
      } catch (fsErr) {
        console.warn("Admin Firestore read:", fsErr.message);
      }
      state.currentUser = { uid: user.uid, email: user.email, name: "Admin", role: "admin" };
      state.role = "admin";
      App.loadAdminDashboard();
      return;
    }
    const snap = await getDoc(doc(db, "users", user.uid));
    if (!snap.exists()) return;
    const userData = { ...snap.data(), uid: user.uid };
    state.currentUser = userData;
    state.role = userData.role;
    if (userData.role === "driver") App.loadDriverDashboard();
    else if (userData.role === "admin") App.loadAdminDashboard();
  } catch (e) { console.warn("Auto-login error:", e); }
});

// ─── INIT ─────────────────────────────────────────────────────────────────
showScreen("screen-landing");
</script>

<!--
════════════════════════════════════════════
FIRESTORE SECURITY RULES — Paste in Firebase Console
Firestore → Rules → Edit → Publish
════════════════════════════════════════════

rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function isAdmin() {
      return request.auth != null && request.auth.token.email == "bonagirispinoj@gmail.com";
    }

    match /users/{uid} {
      allow read:   if request.auth != null && (request.auth.uid == uid || isAdmin());
      allow create: if request.auth != null && request.auth.uid == uid;
      allow update: if request.auth != null && (request.auth.uid == uid || isAdmin());
      allow delete: if isAdmin();
    }

    match /rides/{rideId} {
      allow create: if true;
      allow read:   if true;
      allow update: if true;
      allow delete: if isAdmin();
    }

    match /withdrawals/{wId} {
      allow create: if request.auth != null;
      allow read:   if request.auth != null;
      allow update: if request.auth != null || isAdmin();
    }
  }
}

════════════════════════════════════
FIREBASE SETUP:
1. Firebase Console → Authentication → Sign-in method → Enable Email/Password
2. Create admin account: bonagirispinoj@gmail.com with your password
3. Paste Firestore rules above and Publish
4. If index error on rides: Console → Firestore → Indexes → create index
   Collection: rides | Field: createdAt Descending
════════════════════════════════════
-->

</body>
</html>
