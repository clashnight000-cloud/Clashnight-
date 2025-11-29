<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Clash Night | Free Fire Tournament</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />

  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: "Poppins", system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
    }

    body {
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle at top, #1b1b3a 0, #050510 55%, #000 100%);
      color: #fff;
    }

    .card {
      position: relative;
      width: 420px;
      padding: 22px 24px 26px;
      border-radius: 22px;
      background: rgba(7, 7, 20, 0.96);
      box-shadow:
        0 0 0 1px rgba(255, 255, 255, 0.04),
        0 24px 60px rgba(0, 0, 0, 0.8);
      overflow: hidden;
    }

    .card::before {
      content: "";
      position: absolute;
      inset: -120px;
      background: conic-gradient(
        from 180deg,
        #ffb643,
        #ff4242,
        #ff3f7f,
        #ffb643
      );
      opacity: 0.35;
      filter: blur(14px);
      z-index: -2;
      animation: rotate 8s linear infinite;
    }

    .card::after {
      content: "";
      position: absolute;
      inset: 1.5px;
      border-radius: 20px;
      background: radial-gradient(circle at top, #17172e 0, #050510 55%);
      z-index: -1;
    }

    @keyframes rotate {
      to {
        transform: rotate(360deg);
      }
    }

    .logo-wrap {
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 12px;
    }

    .logo-wrap img {
      width: 150px;
      filter: drop-shadow(0 10px 25px rgba(0, 0, 0, 0.7));
    }

    .title {
      text-align: center;
      font-size: 28px;
      font-weight: 800;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      margin-bottom: 6px;
    }

    .subtitle {
      text-align: center;
      font-size: 13px;
      letter-spacing: 0.18em;
      text-transform: uppercase;
      color: #f0b85d;
      margin-bottom: 18px;
    }

    .info-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 10px;
      font-size: 12px;
    }

    .pill {
      padding: 8px 9px;
      border-radius: 12px;
      background: rgba(255, 255, 255, 0.02);
      border: 1px solid rgba(255, 255, 255, 0.08);
    }

    .pill span {
      display: block;
    }

    .pill-label {
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.16em;
      color: #b0b2ff;
      margin-bottom: 2px;
    }

    .pill-value {
      font-size: 13px;
      font-weight: 600;
    }

    .pill-value.gold {
      color: #ffcc5c;
    }

    .pill-value.red {
      color: #ff5b5b;
    }

    .footer {
      margin-top: 16px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 11px;
      color: #b2b4c9;
    }

    .tag {
      padding: 5px 10px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.03);
      border: 1px solid rgba(255, 255, 255, 0.1);
      text-transform: uppercase;
      letter-spacing: 0.14em;
      font-size: 9px;
    }

    .cta {
      padding: 9px 16px;
      border-radius: 999px;
      border: none;
      outline: none;
      cursor: pointer;
      font-size: 11px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      background: linear-gradient(135deg, #ffb643, #ff4242);
      color: #050510;
      box-shadow: 0 10px 26px rgba(0, 0, 0, 0.85);
      transition: transform 0.15s ease, box-shadow 0.15s ease;
    }

    .cta:hover {
      transform: translateY(-1px);
      box-shadow: 0 14px 30px rgba(0, 0, 0, 0.95);
    }

    .cta:active {
      transform: translateY(0);
      box-shadow: 0 6px 16px rgba(0, 0, 0, 0.7);
    }
  </style>
</head>
<body>
  <div class="card">
    <div class="logo-wrap">
      <!-- yahan apni image ka naam lagao -->
      <img src="IMG_20251129_190725_398.jpg" alt="Clash Night logo" />
    </div>

    <div class="title">Clash Night</div>
    <div class="subtitle">Free Fire Tournament</div>

    <div class="info-grid">
      <div class="pill">
        <span class="pill-label">Date</span>
        <span class="pill-value">01 Dec 2025</span>
      </div>
      <div class="pill">
        <span class="pill-label">Time</span>
        <span class="pill-value gold">8:00 PM</span>
      </div>
      <div class="pill">
        <span class="pill-label">Entry</span>
        <span class="pill-value gold">Free / Squad</span>
      </div>
      <div class="pill">
        <span class="pill-label">Prize Pool</span>
        <span class="pill-value red">₹1,000+</span>
      </div>
    </div>

    <div class="footer">
      <div class="tag">Custom Room • BOOYAH</div>

      <!-- Download APK button -->
      <a
        href="https://ga-fs.primexop.com/12044/androidBuilds/clash-nightV1.apk"
        download="clash-nightV1.apk"
        style="text-decoration: none;"
      >
        <button class          
