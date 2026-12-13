# meusfilmesgratis

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#090b12">
  <title>NightScreen — Movie Lounge</title>
  <style>
    :root { color-scheme: dark; --bg:#090b12; --panel:#141824; --muted:#a8afc0; --accent:#8b5cf6; }
    * { box-sizing:border-box; }
    body { margin:0; background:radial-gradient(ellipse at 50% -20%,#29204b 0%,var(--bg) 55%); color:#f7f7fb; font:16px/1.5 system-ui,-apple-system,Segoe UI,sans-serif; min-height:100vh; }
    header { display:flex; align-items:center; justify-content:space-between; gap:20px; padding:22px clamp(18px,5vw,72px); border-bottom:1px solid #ffffff15; }
    .brand { font-weight:850; letter-spacing:.04em; font-size:1.25rem; }.brand span { color:#a78bfa; }
    nav a { color:#d5d7e2; text-decoration:none; margin-left:22px; font-size:.94rem; }
    main { width:min(1100px,92vw); margin:54px auto 80px; }
    .eyebrow { color:#b9a4ff; text-transform:uppercase; letter-spacing:.16em; font-size:.76rem; font-weight:750; }
    h1 { font-size:clamp(2rem,5vw,3.7rem); line-height:1.08; margin:10px 0 12px; }
    .intro { color:var(--muted); max-width:650px; margin:0 0 30px; }
    .player-card { background:var(--panel); border:1px solid #ffffff17; border-radius:20px; overflow:hidden; box-shadow:0 24px 80px #0008; }
    .player-head { padding:18px 22px; display:flex; justify-content:space-between; align-items:center; gap:12px; }
    .player-head h2 { font-size:1.05rem; margin:0; }
    .tag { color:#d7caff; background:#8b5cf626; border:1px solid #a78bfa55; border-radius:99px; padding:5px 10px; font-size:.75rem; white-space:nowrap; }
    .frame-wrap { position:relative; width:100%; aspect-ratio:16/9; background:#05060a; }
    iframe { position:absolute; inset:0; width:100%; height:100%; border:0; }
    .details { padding:22px; display:grid; grid-template-columns:1fr auto; gap:18px; align-items:center; }
    .details p { color:var(--muted); margin:6px 0 0; }
    .notice { margin-top:22px; padding:16px 18px; border-radius:12px; background:#ffffff08; border:1px solid #ffffff14; color:var(--muted); font-size:.9rem; }
    footer { border-top:1px solid #ffffff15; padding:24px; text-align:center; color:#858da1; font-size:.85rem; }
    @media(max-width:600px) { header { align-items:flex-start; flex-direction:column; } nav a { margin:0 16px 0 0; } main { margin-top:36px; } .details { grid-template-columns:1fr; } }
  </style>
</head>
<body>
  <header>
    <div class="brand">NIGHT<span>SCREEN</span></div>
    <nav aria-label="Main navigation"><a href="#watch">Watch</a><a href="#about">About</a></nav>
  </header>
  <main>
    <div class="eyebrow">Your movie lounge</div>
    <h1>Press play.<br>Settle in.</h1>
    <p class="intro">A simple place to watch films through authorized streaming embeds. Choose a title from your provider and enjoy the show.</p>

    <section class="player-card" id="watch" aria-label="Movie player">
      <div class="player-head">
        <h2>Featured player</h2>
        <span class="tag">EMBEDDED VIDEO</span>
      </div>
      <div class="frame-wrap">
        <iframe
          src="https://example.org"
          title="Embedded Example Page"
          width="600"
          height="400"
          loading="lazy"
          allowfullscreen
          referrerpolicy="strict-origin-when-cross-origin">
        </iframe>
      </div>
      <div class="details">
        <div>
          <strong>Now showing</strong>
          <p>Replace the example embed address with a streaming player URL you have permission to use.</p>
        </div>
        <span class="tag">16:9 PLAYER</span>
      </div>
    </section>

    <section class="notice" id="about">
      <strong>About this site</strong><br>
      NightScreen is a front-end template. It does not host or provide movie files. Only embed content you own or are authorized to stream, and follow the provider's terms.
    </section>
  </main>
  <footer>© 2026 NightScreen · Stream responsibly</footer>
</body>
</html>
