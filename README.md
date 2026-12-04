[index.html](https://github.com/user-attachments/files/35847710/index.html)[Upload<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Joey Joe's Lawn Care — Estimate, Schedule &amp; Reviews</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: Arial, Helvetica, sans-serif;
    background: #14171a;
    color: #f4f5f7;
    line-height: 1.45;
  }
  .topbar {
    background: #1d2227;
    border-bottom: 3px solid #eab308;
    padding: 14px 20px;
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
  }
  .brand { font-size: 1.2rem; font-weight: bold; color: #eab308; }
  .subbrand { font-size: 0.85rem; color: #cbd5e1; }
  .phone-pill {
    display: inline-block;
    background: #eab308;
    color: #111;
    font-weight: bold;
    padding: 6px 12px;
    border-radius: 6px;
    text-decoration: none;
    font-size: 0.92rem;
  }
  .container {
    max-width: 1000px;
    margin: 20px auto;
    padding: 0 16px 20px;
    display: grid;
    grid-template-columns: 1.15fr 0.85fr;
    gap: 18px;
  }
  .section-wrap {
    max-width: 1000px;
    margin: 0 auto 24px;
    padding: 0 16px;
  }
  @media (max-width: 820px) {
    .container { grid-template-columns: 1fr; }
  }
  .card {
    background: #1e2329;
    border: 1px solid #333b45;
    border-radius: 10px;
    padding: 18px;
    margin-bottom: 16px;
  }
  .card.gold-accent { border-top: 4px solid #eab308; }
  h2 { margin: 0 0 12px; font-size: 1.1rem; color: #eab308; }
  label { display: block; font-size: 0.88rem; margin-bottom: 5px; color: #e2e8f0; }
  input[type="text"], input[type="tel"], input[type="date"], select {
    width: 100%;
    padding: 9px 11px;
    border-radius: 6px;
    border: 1px solid #475569;
    background: #121518;
    color: #fff;
    font-size: 0.95rem;
    margin-bottom: 12px;
    font-family: Arial, Helvetica, sans-serif;
  }
  .row-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
  }
  @media (max-width: 600px) {
    .row-2 { grid-template-columns: 1fr; }
  }
  .service-box {
    border: 1px solid #333b45;
    background: #161a1e;
    border-radius: 8px;
    padding: 10px 12px;
    margin-bottom: 10px;
  }
  .service-head { display: flex; align-items: center; gap: 8px; font-weight: bold; cursor: pointer; }
  .followup { margin-top: 10px; padding-top: 10px; border-top: 1px dashed #334155; display: none; }
  .followup.active { display: block; }
  .quote-box {
    background: #14181c;
    border: 2px solid #eab308;
    border-radius: 10px;
    padding: 16px;
    margin-bottom: 14px;
  }
  .quote-price { font-size: 1.7rem; font-weight: bold; color: #eab308; margin: 4px 0; }
  .badge {
    display: inline-block;
    padding: 3px 9px;
    border-radius: 999px;
    font-size: 0.78rem;
    font-weight: bold;
    background: #eab308;
    color: #111;
    margin-bottom: 8px;
  }
  .review-box {
    background: #191f26;
    border: 1px solid #eab308;
    border-radius: 10px;
    padding: 15px;
    margin-bottom: 14px;
  }
  .review-stars { color: #eab308; font-weight: bold; font-size: 0.95rem; margin-bottom: 4px; }
  .btn {
    background: #eab308;
    color: #111;
    border: none;
    border-radius: 6px;
    padding: 10px 14px;
    font-weight: bold;
    cursor: pointer;
    font-size: 0.92rem;
    text-decoration: none;
    display: inline-block;
  }
  .btn.secondary { background: #334155; color: #f8fafc; }
  .btn-row { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
  .small { font-size: 0.82rem; color: #94a3b8; }
  .notice {
    background: #161b22;
    border-left: 3px solid #eab308;
    padding: 10px 12px;
    border-radius: 6px;
    font-size: 0.84rem;
    color: #e2e8f0;
    margin-top: 10px;
  }
  .review-highlights {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-top: 12px;
  }
  @media (max-width: 650px) {
    .review-highlights { grid-template-columns: 1fr; }
  }
  .quote-card {
    background: #161a1e;
    border: 1px solid #334155;
    border-radius: 8px;
    padding: 12px;
  }
</style>
</head>
<body>
<div class="topbar">
  <div>
    <div class="brand">JOEY JOE'S LAWN CARE</div>
    <div class="subbrand">260 Limerick Rd, Wexford, PA 15090 • 7-Mile Radius • Estimates &amp; Scheduling</div>
  </div>
  <div class="btn-row">
    <a class="phone-pill" href="tel:7243211833">Call / Text: (724) 321-1833</a>
  </div>
</div>

<form id="estimateForm" name="joey-joes-estimate-request" method="POST" data-netlify="true" netlify-honeypot="bot-field">
  <input type="hidden" name="form-name" value="joey-joes-estimate-request">
  <p style="display:none;"><label>Don’t fill this out: <input name="bot-field"></label></p>
  <input type="hidden" id="hiddenRoughEstimate" name="rough_estimate_quoted" value="$0">
  <input type="hidden" id="hiddenSelectedServices" name="selected_services" value="None selected">
  <input type="hidden" id="hiddenRadiusStatus" name="radius_status" value="Inside 7-Mile Wexford Radius">

  <div class="container">
    <div>
      <div class="card gold-accent">
        <h2>1. Property &amp; Contact Info</h2>
        <div class="row-2">
          <div>
            <label for="customerName">Customer Name *</label>
            <input id="customerName" name="customer_name" type="text" required placeholder="e.g., Alex Morgan">
          </div>
          <div>
            <label for="customerPhone">Best Phone Number for Text/Call *</label>
            <input id="customerPhone" name="customer_phone" type="tel" required placeholder="e.g., (412) 555-0199">
          </div>
        </div>

        <label for="addressInput">Street Address / City / ZIP (7-Mile Wexford Check) *</label>
        <input id="addressInput" name="property_address" type="text" required value="" placeholder="Enter street address, city, or ZIP">

        <label for="zoneSelect">Route Distance from Wexford (7-Mile Target)</label>
        <select id="zoneSelect" name="route_distance">
          <option value="2.5" selected>Within 3 miles of Wexford (~2.5 mi — Core Route)</option>
          <option value="5.5">3 to 7 miles out — Gibsonia / Allison Park / Warrendale (~5.5 mi)</option>
          <option value="9.5">7 to 12 miles out — Cranberry / Butler corridor (~9.5 mi — Edge Check)</option>
        </select>
      </div>

      <div class="card">
        <h2>2. Select Services for Rough Estimate</h2>

        <div class="service-box">
          <label class="service-head"><input type="checkbox" id="svcSnow"> Snow Removal (Residential Only)</label>
          <div id="fuSnow" class="followup">
            <label for="drivewaySize">Do you know how big your driveway is?</label>
            <select id="drivewaySize">
              <option value="2car">Yes — 2-Car Driveway ($65)</option>
              <option value="4car" selected>Yes — 4-Car Driveway ($80)</option>
              <option value="6car">Yes — 6-Car / Long Driveway ($105)</option>
              <option value="unsure">Not sure — Standard residential estimate ($75)</option>
            </select>

            <label for="snowArea">Driveway only or driveways + walkways/steps?</label>
            <select id="snowArea">
              <option value="driveway">Driveway only (+$0)</option>
              <option value="walks" selected>Driveway + walkways &amp; front steps (+$20)</option>
            </select>

            <label for="saltBags">Do you want salt? ($20 per bag)</label>
            <select id="saltBags">
              <option value="0">No salt needed (0 bags — $0)</option>
              <option value="1">1 bag of salt ($20)</option>
              <option value="2" selected>2 bags of salt ($40)</option>
              <option value="3">3 bags of salt ($60)</option>
              <option value="4">4 bags of salt ($80)</option>
            </select>
          </div>
        </div>

        <div class="service-box">
          <label class="service-head"><input type="checkbox" id="svcMowing"> Lawn Mowing</label>
          <div id="fuMowing" class="followup">
            <label for="grassHeight">How tall/overgrown is the grass right now?</label>
            <select id="grassHeight">
              <option value="45">Standard maintenance height ($45)</option>
              <option value="65">Slightly tall / missed a week ($65)</option>
              <option value="90">Overgrown / heavy cut ($90)</option>
            </select>
          </div>
        </div>

        <div class="service-box">
          <label class="service-head"><input type="checkbox" id="svcCleanup"> Spring / Fall Cleanup</label>
          <div id="fuCleanup" class="followup">
            <label for="cleanupType">Cleanup scope</label>
            <select id="cleanupType">
              <option value="110">Leaf / light debris pickup ($110)</option>
              <option value="175">Branches &amp; yard debris ($175)</option>
              <option value="260">Full bed &amp; property reset ($260)</option>
            </select>
          </div>
        </div>

        <div class="service-box">
          <label class="service-head"><input type="checkbox" id="svcShrubs"> Shrub Trimming</label>
          <div id="fuShrubs" class="followup">
            <label for="shrubCount">Roughly how many shrubs/bushes?</label>
            <select id="shrubCount">
              <option value="75">1–6 shrubs ($75)</option>
              <option value="125">7–15 shrubs ($125)</option>
              <option value="185">16+ shrubs ($185)</option>
            </select>
          </div>
        </div>

        <div class="service-box">
          <label class="service-head"><input type="checkbox" id="svcMulch"> Mulch Installation</label>
          <div id="fuMulch" class="followup">
            <label for="mulchSupply">Who supplies the mulch?</label>
            <select id="mulchSupply">
              <option value="125">Joey Joe Supplies Mulch ($125 / yard)</option>
              <option value="75">Customer Supplies / Buys Mulch ($75 / yard)</option>
            </select>
            <label for="mulchYards">Estimated cubic yards</label>
            <select id="mulchYards">
              <option value="2">2 yards</option>
              <option value="4" selected>4 yards</option>
              <option value="6">6 yards</option>
              <option value="8">8 yards</option>
            </select>
          </div>
        </div>
      </div>

      <div class="card gold-accent">
        <h2>3. Want to Proceed? Schedule &amp; Alert Joe</h2>
        <div class="row-2">
          <div>
            <label for="schedDate">Preferred Date</label>
            <input id="schedDate" name="preferred_date" type="date" value="">
          </div>
          <div>
            <label for="schedWindow">Preferred Window</label>
            <select id="schedWindow" name="preferred_window">
              <option value="Morning (7:00 AM – 10:00 AM)" selected>Morning (7:00 AM – 10:00 AM)</option>
              <option value="Midday (10:00 AM – 1:00 PM)">Midday (10:00 AM – 1:00 PM)</option>
              <option value="Afternoon (1:00 PM – 4:00 PM)">Afternoon (1:00 PM – 4:00 PM)</option>
              <option value="Snowfall Trigger (As soon as safe / cleared)">Snowfall Trigger (As soon as safe / cleared)</option>
            </select>
          </div>
        </div>
        <label for="schedNotes">Gate / Driveway / Access Notes</label>
        <input id="schedNotes" name="access_notes" type="text" placeholder="e.g., Gate code, pets, driveway slope, or special instructions">
        <div class="btn-row">
          <button class="btn" id="bookBtn" type="submit">Proceed &amp; Alert Joe</button>
          <button class="btn secondary" id="icsBtn" type="button">Download Calendar (.ics)</button>
          <a class="btn secondary" href="tel:7243211833">Call / Text (724) 321-1833</a>
        </div>
        <div id="schedConfirm" class="notice" style="display:none;"></div>
      </div>
    </div>

    <div>
      <div class="quote-box">
        <div class="badge" id="radiusBadge">INSIDE 7-MILE WEXFORD RADIUS</div>
        <div class="small">ROUGH ESTIMATE (UPDATES LIVE)</div>
        <div class="quote-price" id="quoteRange">$0</div>
        <div class="small" id="quoteBreakdown">Select a service to see a rough estimate.</div>
        <p class="small" style="margin-top:10px; margin-bottom:10px;">
          <strong>Payment &amp; Invoice Terms:</strong> Payment due upon completion via card, cash, check, or debit. Approved exception invoices require a card on file and have a <strong>3-day payment window</strong>. Questions? Call/Text <strong>(724) 321-1833</strong>.
        </p>
      </div>

      <div class="review-box">
        <div class="review-stars">★★★★★ 5.0 Rated on Google (14 Reviews)</div>
        <div class="small" style="margin-bottom:10px;">
          Happy with your snow clearing or lawn service? Tap below to leave a review for <strong>JoeyJoe's Lawn Care</strong> directly on Google.
        </div>
        <div class="btn-row">
          <a class="btn" href="https://g.page/r/CemLdKpQCOF-EBM/review" target="_blank" rel="noopener noreferrer">
            Leave a Google Review
          </a>
        </div>
      </div>
    </div>
  </div>
</form>

<div class="section-wrap">
  <div class="card gold-accent">
    <h2>Customer Reviews on Google — ★★★★★ 5.0 (14 Reviews)</h2>
    <p class="small" style="margin-top:0;">
      See what Wexford neighbors say about JoeyJoe's Lawn Care, or click below to share your own feedback and photos on Google. Need quick service? Call or text <strong><a href="tel:7243211833" style="color:#eab308; text-decoration:none;">(724) 321-1833</a></strong>.
    </p>
    <div class="review-highlights">
      <div class="quote-card">
        <div class="review-stars">★★★★★ • Diana Kay</div>
        <div class="small" style="color:#e2e8f0;">"Excellent service every single time."</div>
      </div>
      <div class="quote-card">
        <div class="review-stars">★★★★★ • Abigail Suh</div>
        <div class="small" style="color:#e2e8f0;">"He’s very responsive and communicative, and in general so easy to work with."</div>
      </div>
    </div>
    <div class="btn-row" style="margin-top:14px;">
      <a class="btn" href="https://g.page/r/CemLdKpQCOF-EBM/review" target="_blank" rel="noopener noreferrer">
        Write a Review on Google
      </a>
      <a class="btn secondary" href="tel:7243211833">
        Call / Text (724) 321-1833
      </a>
    </div>
  </div>
</div>

<script>
const ids = [
  "customerName","customerPhone","addressInput","zoneSelect","svcSnow","drivewaySize","snowArea","saltBags",
  "svcMowing","grassHeight","svcCleanup","cleanupType","svcShrubs","shrubCount","svcMulch","mulchSupply","mulchYards",
  "schedDate","schedWindow","schedNotes"
];

let latestQuoteText = "$0";
let latestPartsText = "None selected";
let latestMiles = 2.5;

function toggleFollowups() {
  document.getElementById("fuSnow").classList.toggle("active", document.getElementById("svcSnow").checked);
  document.getElementById("fuMowing").classList.toggle("active", document.getElementById("svcMowing").checked);
  document.getElementById("fuCleanup").classList.toggle("active", document.getElementById("svcCleanup").checked);
  document.getElementById("fuShrubs").classList.toggle("active", document.getElementById("svcShrubs").checked);
  document.getElementById("fuMulch").classList.toggle("active", document.getElementById("svcMulch").checked);
}

function calculateEstimate() {
  toggleFollowups();
  let base = 0;
  let parts = [];

  if (document.getElementById("svcSnow").checked) {
    const dwMap = {
      "2car": { price: 65, label: "2-Car Driveway ($65)" },
      "4car": { price: 80, label: "4-Car Driveway ($80)" },
      "6car": { price: 105, label: "6-Car Driveway ($105)" },
      "unsure": { price: 75, label: "Unsure Driveway Size ($75)" }
    };
    const dw = dwMap[document.getElementById("drivewaySize").value];
    const walks = document.getElementById("snowArea").value === "walks" ? 20 : 0;
    const saltCount = parseInt(document.getElementById("saltBags").value, 10) || 0;
    const saltCost = saltCount * 20;
    base += dw.price + walks + saltCost;
    parts.push(dw.label + (walks ? " + Walks/Steps ($20)" : "") + (saltCount ? ` + ${saltCount} Salt ($${saltCost})` : ""));
  }

  if (document.getElementById("svcMowing").checked) {
    const m = parseInt(document.getElementById("grassHeight").value, 10);
    base += m;
    parts.push(`Mowing ($${m})`);
  }

  if (document.getElementById("svcCleanup").checked) {
    const c = parseInt(document.getElementById("cleanupType").value, 10);
    base += c;
    parts.push(`Cleanup ($${c})`);
  }

  if (document.getElementById("svcShrubs").checked) {
    const s = parseInt(document.getElementById("shrubCount").value, 10);
    base += s;
    parts.push(`Shrubs ($${s})`);
  }

  if (document.getElementById("svcMulch").checked) {
    const rate = parseInt(document.getElementById("mulchSupply").value, 10);
    const yards = parseInt(document.getElementById("mulchYards").value, 10);
    const totalMulch = rate * yards;
    base += totalMulch;
    const who = rate === 125 ? "Joe supplies" : "Customer supplies";
    parts.push(`Mulch ${yards} yd @ $${rate}/yd (${who} = $${totalMulch})`);
  }

  const low = base;
  const high = base > 0 ? Math.round(base * 1.15) : 0;
  latestQuoteText = base > 0 ? `$${low} – $${high}` : "$0";
  latestPartsText = parts.length ? parts.join(" | ") : "None selected";

  document.getElementById("quoteRange").textContent = latestQuoteText;
  document.getElementById("quoteBreakdown").textContent = parts.length ? parts.join(" • ") : "Select a service to see a rough estimate.";
  document.getElementById("hiddenRoughEstimate").value = latestQuoteText;
  document.getElementById("hiddenSelectedServices").value = latestPartsText;

  latestMiles = parseFloat(document.getElementById("zoneSelect").value);
  const badge = document.getElementById("radiusBadge");

  if (latestMiles <= 7.0) {
    badge.textContent = "INSIDE 7-MILE WEXFORD RADIUS";
    badge.style.background = "#eab308";
    badge.style.color = "#111";
    document.getElementById("hiddenRadiusStatus").value = `Inside 7-Mile Wexford Radius (~${latestMiles} mi)`;
  } else {
    badge.textContent = "OUTSIDE 7-MILE RADIUS (CHECK ROUTE)";
    badge.style.background = "#f97316";
    badge.style.color = "#111";
    document.getElementById("hiddenRadiusStatus").value = `Outside 7-Mile Radius (~${latestMiles} mi)`;
  }
}

ids.forEach(id => {
  document.getElementById(id).addEventListener("input", calculateEstimate);
  document.getElementById(id).addEventListener("change", calculateEstimate);
});

document.getElementById("estimateForm").addEventListener("submit", async (e) => {
  e.preventDefault();
  calculateEstimate();
  const form = e.target;
  const name = document.getElementById("customerName").value.trim() || "Customer";
  const phone = document.getElementById("customerPhone").value.trim() || "";
  const sDate = document.getElementById("schedDate").value || "Flexible date";
  const sWin = document.getElementById("schedWindow").value;
  const el = document.getElementById("schedConfirm");
  const btn = document.getElementById("bookBtn");

  btn.disabled = true;
  btn.textContent = "Sending Request to Joe...";

  try {
    const formData = new FormData(form);
    const body = new URLSearchParams(formData).toString();
    const res = await fetch("/", {
      method: "POST",
      headers: { "Content-Type": "application/x-www-form-urlencoded" },
      body
    });
    if (!res.ok) throw new Error("Network error");
    el.style.display = "block";
    el.innerHTML = `<strong>Request Sent to Joey Joe's Lawn Care!</strong> Thank you, ${name}. We received your rough estimate of <strong>${latestQuoteText}</strong> (${latestPartsText}) for <strong>${sDate}</strong> (${sWin}) and will reach out to <strong>${phone}</strong> shortly.`;
  } catch (err) {
    el.style.display = "block";
    el.innerHTML = `<strong>Rough Estimate Ready (${latestQuoteText}):</strong> Tap <a href="sms:7243211833" style="color:#eab308; font-weight:bold;">Text (724) 321-1833</a> or call to lock in <strong>${sDate}</strong> (${sWin}).`;
  } finally {
    btn.disabled = false;
    btn.textContent = "Proceed & Alert Joe";
  }
});

document.getElementById("icsBtn").addEventListener("click", () => {
  const rawDate = (document.getElementById("schedDate").value || "2026-12-05").replace(/-/g, "");
  const name = document.getElementById("customerName").value.trim() || "Customer";
  const addr = document.getElementById("addressInput").value.trim() || "Wexford, PA";
  const win = document.getElementById("schedWindow").value;
  const notes = document.getElementById("schedNotes").value.trim() || "";
  const ics = [
    "BEGIN:VCALENDAR",
    "VERSION:2.0",
    "PRODID:-//Joey Joes Lawn Care//Schedule//EN",
    "BEGIN:VEVENT",
    `DTSTART:${rawDate}T080000`,
    `DTEND:${rawDate}T093000`,
    `SUMMARY:Joey Joe's Lawn Care - ${name}`,
    `LOCATION:${addr}`,
    `DESCRIPTION:Phone: (724) 321-1833 | Window: ${win} | Estimate: ${latestQuoteText} | Services: ${latestPartsText} | Notes: ${notes}`,
    "END:VEVENT",
    "END:VCALENDAR"
  ].join("\r\n");
  const blob = new Blob([ics], { type: "text/calendar;charset=utf-8" });
  const url = URL.createObjectURL(blob);
  const a = document.createElement("a");
  a.href = url;
  a.download = `joey-joes-${rawDate}.ics`;
  document.body.appendChild(a);
  a.click();
  document.body.removeChild(a);
  URL.revokeObjectURL(url);
  document.getElementById("schedConfirm").style.display = "block";
  document.getElementById("schedConfirm").innerHTML = `<strong>Calendar Event Downloaded:</strong> <code>joey-joes-${rawDate}.ics</code> ready to open in Google Calendar.`;
});

calculateEstimate();
</script>
</body>
</html>ing index.html…]()
