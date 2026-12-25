<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>RC FPV Intercom — Phone & Laptop Link</title>
  <script src="https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js"></script>
  <style>
    :root {
      --bg: #0b0e14;
      --panel: #131822;
      --panel-2: #1a2130;
      --border: #2a3448;
      --text: #e6edf7;
      --muted: #8b9bb4;
      --accent: #38bdf8;
      --accent-2: #22c55e;
      --warn: #f59e0b;
      --danger: #ef4444;
    }

    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, Helvetica, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100dvh;
      display: flex;
      flex-direction: column;
    }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      padding: 12px 16px;
      background: var(--panel);
      border-bottom: 1px solid var(--border);
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 700;
      letter-spacing: 0.02em;
    }

    .dot {
      width: 10px;
      height: 10px;
      border-radius: 50%;
      background: var(--muted);
      box-shadow: 0 0 0 3px rgba(139, 155, 180, 0.15);
    }
    .dot.ok { background: var(--accent-2); box-shadow: 0 0 0 3px rgba(34, 197, 94, 0.2); }
    .dot.wait { background: var(--warn); box-shadow: 0 0 0 3px rgba(245, 158, 11, 0.2); }
    .dot.err { background: var(--danger); box-shadow: 0 0 0 3px rgba(239, 68, 68, 0.2); }

    .status-wrap {
      display: flex;
      align-items: center;
      gap: 8px;
      font-size: 0.875rem;
      color: var(--muted);
    }

    main {
      flex: 1;
      width: 100%;
      max-width: 1080px;
      margin: 0 auto;
      padding: 16px;
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
    }

    .role-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 14px;
    }

    .role-btn {
      text-align: left;
      background: var(--panel-2);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 18px;
      color: var(--text);
      cursor: pointer;
      transition: border-color 0.15s, transform 0.1s;
    }
    .role-btn:hover { border-color: var(--accent); transform: translateY(-1px); }
    .role-btn h2 { margin: 0 0 6px; font-size: 1.15rem; }
    .role-btn p { margin: 0; color: var(--muted); font-size: 0.9rem; line-height: 1.4; }

    .row {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
    }

    input[type="text"] {
      flex: 1;
      min-width: 180px;
      background: var(--bg);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 11px 14px;
      font-size: 1rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
    }

    button {
      background: var(--panel-2);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 11px 15px;
      font-size: 0.95rem;
      font-weight: 600;
      cursor: pointer;
      user-select: none;
    }
    button:hover { border-color: var(--accent); }
    button.primary { background: #0284c7; border-color: #38bdf8; color: #fff; }
    button.active { background: #15803d; border-color: #4ade80; color: #fff; }
    button.danger { background: #991b1b; border-color: #f87171; color: #fff; }
    button:disabled { opacity: 0.5; cursor: not-allowed; }

    .video-stage {
      position: relative;
      width: 100%;
      aspect-ratio: 16 / 9;
      background: #05070b;
      border-radius: 12px;
      overflow: hidden;
      border: 1px solid var(--border);
    }

    video {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .mirror-x { transform: scaleX(-1); }

    .reverse-overlay {
      position: absolute;
      inset: 0;
      pointer-events: none;
      display: none;
      align-items: flex-end;
      justify-content: center;
      padding-bottom: 8%;
      background: linear-gradient(to top, rgba(0, 0, 0, 0.35), transparent 45%);
    }
    .reverse-overlay.on { display: flex; }

    .reverse-badge {
      position: absolute;
      top: 12px;
      left: 12px;
      background: rgba(245, 158, 11, 0.92);
      color: #090c10;
      font-weight: 800;
      font-size: 0.78rem;
      padding: 4px 10px;
      border-radius: 999px;
      letter-spacing: 0.06em;
    }

    .cam-lines {
      width: 72%;
      height: 55%;
      border-bottom: 4px solid rgba(34, 197, 94, 0.85);
      border-left: 4px solid rgba(245, 158, 11, 0.85);
      border-right: 4px solid rgba(245, 158, 11, 0.85);
      border-radius: 0 0 18px 18px;
      position: relative;
    }
    .cam-lines::after {
      content: "";
      position: absolute;
      left: 12%;
      right: 12%;
      bottom: 38%;
      border-bottom: 3px solid rgba(239, 68, 68, 0.85);
    }

    .room-code {
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 1.25rem;
      font-weight: 700;
      letter-spacing: 0.14em;
      color: var(--accent);
    }

    .hint { color: var(--muted); font-size: 0.875rem; line-height: 1.45; margin: 8px 0 0; }
    .hidden { display: none !important; }
    .ptt-zone { display: flex; gap: 10px; flex-wrap: wrap; align-items: center; }
    .ptt-btn { min-width: 190px; }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <span>RC FPV INTERCOM</span>
    </div>
    <div class="status-wrap">
      <span id="statusDot" class="dot"></span>
      <span id="statusText">Select role</span>
    </div>
  </header>

  <main>
    <!-- Role Picker -->
    <section id="roleScreen" class="card">
      <h1 style="margin:0 0 8px;font-size:1.35rem;">Choose Device Role</h1>
      <p class="hint" style="margin:0 0 14px;">No driving controls included. Uses WebRTC peer-to-peer video/audio via PeerJS. Host over HTTPS for iPhone 12 camera/mic access.</p>
      <div class="role-grid">
        <button id="pickPhone" class="role-btn" type="button">
          <h2>Phone End (RC Car)</h2>
          <p>Streams iPhone 12 camera &amp; mic. Receives remote camera flip, reverse-mode mirror, mic mute, and laptop intercom audio.</p>
        </button>
        <button id="pickLaptop" class="role-btn" type="button">
          <h2>Laptop End (Viewer &amp; Com
