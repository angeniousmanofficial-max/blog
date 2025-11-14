


<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Coolie (1983) — Movie Review</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap" rel="stylesheet">
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--muted:#94a3b8;--accent:#f59e0b;--glass: rgba(255,255,255,0.04)}
    *{box-sizing:border-box}
    body{font-family:Inter,system-ui,-apple-system,Segoe UI,Roboto,"Helvetica Neue",Arial; margin:0; background:linear-gradient(180deg,#071022 0%, #0a1530 100%); color:#e6eef8; -webkit-font-smoothing:antialiased}
    .container{max-width:900px;margin:48px auto;padding:24px}
    .card{background:linear-gradient(180deg, rgba(255,255,255,0.03), rgba(255,255,255,0.02)); padding:24px;border-radius:12px;box-shadow:0 6px 24px rgba(2,6,23,0.6);}
    header{display:flex;gap:18px;align-items:center}
    .poster{width:120px;height:170px;border-radius:8px;background:linear-gradient(90deg,#0b2b4a,#0b1f3a);display:flex;align-items:center;justify-content:center;color:var(--muted);font-weight:600}
    h1{margin:0;font-size:20px}
    .meta{color:var(--muted);font-size:13px;margin-top:6px}
    .rating{margin-left:auto;text-align:right}
    .rating .score{display:inline-block;background:var(--accent);color:#061018;padding:6px 10px;border-radius:8px;font-weight:700}
    main{margin-top:18px;display:grid;grid-template-columns:1fr;gap:16px}
    .tags{display:flex;gap:8px;flex-wrap:wrap}
    .tag{background:var(--glass);padding:6px 10px;border-radius:999px;color:var(--muted);font-size:13px}
    .section{background:rgba(255,255,255,0.02);padding:14px;border-radius:10px}
    .section h3{margin:0 0 8px 0}
    ul{margin:8px 0 0 18px}
    footer{display:flex;gap:8px;align-items:center;margin-top:18px}
    button{background:transparent;border:1px solid rgba(255,255,255,0.06);color:inherit;padding:8px 12px;border-radius:8px;cursor:pointer}
    .short{display:none}
    @media (max-width:640px){.poster{display:none}.rating{text-align:left}}
  </style>
</head>
<body>
  <div class="container">
    <div class="card">
      <header>
        <div class="poster">POSTER</div>
        <div>
          <h1>Coolie <small style="color:var(--muted);font-weight:600">(1983) — Review</small></h1>
          <div class="meta">Director: Manmohan Desai • Starring: Amitabh Bachchan, Rati Agnihotri, Rishi Kapoor • Genre: Action / Drama</div>
          <div class="tags" style="margin-top:10px">
            <span class="tag">80s Bollywood</span>
            <span class="tag">Masala</span>
            <span class="tag">Classic</span>
            <span class="tag">Nostalgia</span>
          </div>
        </div>
        <div class="rating">
          <div style="font-size:12px;color:var(--muted)">Editor score</div>
          <div class="score" style="margin-top:6px">7.5 / 10</div>
        </div>
      </header><main>
    <section class="section">
      <h3>Quick Summary</h3>
      <p class="short">A classic Amitabh Bachchan action-drama: emotional, loud, and full of 80s masala.</p>
      <p class="full">"Coolie" follows Iqbal, a brave and hardworking coolie who stands up against injustice. Packed with action, family sentiment, comic beats and melodramatic twists, the movie is quintessential 80s Bollywood — larger-than-life performances, punchy dialogues, and memorable music. The film is also remembered for Amitabh Bachchan's real on-set injury during shooting, which became part of its legacy.</p>
    </section>

    <section class="section">
      <h3>What Works</h3>
      <ul>
        <li>Powerful performance by Amitabh Bachchan — the movie belongs to him.</li>
        <li>Strong emotional core (mother–son sentiment) that connects with many viewers.</li>
        <li>High nostalgia value for fans of 80s Bollywood — big set pieces and classic songs.</li>
      </ul>
    </section>

    <section class="section">
      <h3>What Might Not Work for Modern Viewers</h3>
      <ul>
        <li>Over-the-top drama and unrealistic action sequences typical of the era.</li>
        <li>Pacing and storytelling conventions feel dated compared to contemporary cinema.</li>
        <li>Effects and production design show their age.</li>
      </ul>
    </section>

    <section class="section">
      <h3>Music & Highlights</h3>
      <p>Memorable songs and background score fit the movie's emotional beats — tracks like "Saari Duniya Ka Boj" still ring a bell for many viewers. The film's set-pieces and Amitabh's punch dialogues are highlights.</p>
    </section>

    <section class="section">
      <h3>Verdict</h3>
      <p><strong>Must-watch for:</strong> Fans of Amitabh Bachchan, lovers of retro masala cinema, and viewers who enjoy high-emotion family dramas. <strong>Not ideal for:</strong> Those seeking subtle or modern storytelling.</p>
    </section>

  </main>

  <footer>
    <button id="toggleShort">Toggle short/long review</button>
    <button id="printBtn">Print</button>
    <div style="margin-left:auto;color:var(--muted);font-size:13px">Made with ♥ — quick HTML review</div>
  </footer>
</div>

  </div>  <script>
    const toggle = document.getElementById('toggleShort');
    const shortP = document.querySelector('.short');
    const fullP = document.querySelector('.full');
    const printBtn = document.getElementById('printBtn');
    let showingShort = false;
    function updateView(){
      if(showingShort){ shortP.style.display='block'; fullP.style.display='none'; }
      else{ shortP.style.display='none'; fullP.style.display='block'; }
    }
    toggle.addEventListener('click',()=>{ showingShort = !showingShort; updateView(); });
    printBtn.addEventListener('click',()=>window.print());
    updateView();
  </script></body>
</html>
