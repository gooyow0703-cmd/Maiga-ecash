maigaecash<!doctype html>

<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Maiga eCash (MGE)</title>
  <style>
    :root{--bg:#071027;--card:#071b35;--accent:#1976d2;--muted:#9fb8d9;--glass:rgba(255,255,255,0.04)}
    *{box-sizing:border-box;font-family:Inter, system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial}
    body{margin:0;background:linear-gradient(180deg,#021125 0%, #051a2b 100%);color:#eaf4ff;-webkit-font-smoothing:antialiased}
    .wrap{max-width:980px;margin:40px auto;padding:24px}
    header{display:flex;gap:16px;align-items:center}
    .logo{
      width:88px;height:88px;border-radius:50%;display:flex;align-items:center;justify-content:center;background:linear-gradient(145deg,var(--accent),#4fa3ff);box-shadow:0 8px 30px rgba(25,118,210,0.25);font-weight:700;font-size:28px;color:white}
    h1{font-size:28px;margin:0}
    p.lead{color:var(--muted);margin-top:6px}.card{background:var(--card);padding:22px;border-radius:14px;margin-top:22px;box-shadow:0 6px 30px rgba(2,8,23,0.6)}

.grid{display:grid;grid-template-columns:1fr 320px;gap:18px}
.info dt{color:var(--muted);font-size:13px}
.info dd{margin:6px 0 16px 0;font-size:18px}

.cta{display:flex;gap:12px;align-items:center}
.btn{background:var(--accent);color:white;padding:12px 16px;border-radius:10px;text-decoration:none;font-weight:600}
.btn.secondary{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted)}

.footer{margin-top:26px;color:var(--muted);font-size:13px}

/* responsive */
@media (max-width:820px){.grid{grid-template-columns:1fr;}.logo{width:72px;height:72px;font-size:22px}}

  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="logo" id="logoEl">MGE</div>
      <div>
        <h1>Maiga eCash <small style="opacity:.9">(MGE)</small></h1>
        <p class="lead">Token cusub oo ku saleysan eCash — loogu talagalay fududeynta lacag-bixinta dhijitaalka ah.</p>
      </div>
    </header><div class="card">
  <div class="grid">
    <div>
      <h2 style="margin-top:0">About Maiga eCash</h2>
      <p style="color:var(--muted)">Maiga eCash waa token (MGE) oo lagu abuuray blockchain-ka eCash (XEC). Waa token loogu talagalay isticmaalka maalinlaha ah, abaalmarinta bulshada, iyo tijaabinta adeegyada micro-payments.</p>

      <dl class="info">
        <dt>Token Name</dt>
        <dd>Maiga eCash</dd>

        <dt>Ticker</dt>
        <dd>MGE</dd>

        <dt>Decimals</dt>
        <dd>2</dd>

        <dt>Initial Supply</dt>
        <dd>10,000,000 MGE</dd>
      </dl>

      <div class="cta">
        <a class="btn" href="#" onclick="copySample()">Copy Token Details</a>
        <a class="btn secondary" href="#contact">Contact</a>
      </div>

      <div class="footer">
        <p><strong>Tip:</strong> Si aad token-ka u abuurto, isticmaal Cashtab (https://cashtab.com) — buuxi magac, ticker, decimals, iyo initial supply sida kore.</p>
      </div>
    </div>

    <aside>
      <h3 style="margin-top:0">Token Preview</h3>
      <div style="background:var(--glass);padding:16px;border-radius:12px;text-align:center">
        <!-- If you have a coin image, replace the inner div with an <img src="logo.png" /> -->
        <div style="width:220px;height:220px;margin:8px auto;border-radius:50%;background:radial-gradient(circle at 30% 25%, #6fb3ff, #1976d2);display:flex;align-items:center;justify-content:center;color:white;font-size:42px;font-weight:700;box-shadow:0 12px 30px rgba(25,118,210,0.28)">MGE</div>
        <p style="color:var(--muted);margin-top:8px">Maiga eCash — 10,000,000 MGE</p>
      </div>

      <div style="margin-top:14px;padding:12px;background:rgba(255,255,255,0.02);border-radius:10px;text-align:center">
        <p style="margin:6px 0;color:var(--muted)">Want an icon file? Save a PNG at 512×512 and name it <code>logo.png</code>, then replace the preview div with an <code>&lt;img src="logo.png" alt="MGE"/&gt;</code>.</p>
      </div>
    </aside>
  </div>

  <section id="contact" style="margin-top:18px">
    <h3>Contact</h3>
    <p style="color:var(--muted)">Email: <a href="mailto:hello@maigacoin.example" style="color:var(--muted)">hello@maigacoin.example</a> (replace with your address)</p>
  </section>
</div>

<footer style="text-align:center;color:var(--muted);margin-top:14px">Made for <strong>Maiga eCash (MGE)</strong> — Simple one-page token site</footer>

  </div>  <script>
    function copySample(){
      const text = `Name: Maiga eCash\nTicker: MGE\nDecimals: 2\nInitial supply: 10000000`;
      navigator.clipboard?.writeText(text).then(()=>{alert('Token details copied to clipboard!')}, ()=>{prompt('Copy manually:', text)})
    }
  </script></body>
</html>
