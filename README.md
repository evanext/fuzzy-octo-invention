[morethan-card-generator (1).html](https://github.com/user-attachments/files/26706725/morethan-card-generator.1.html)
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>#MoreThan – Infertility Awareness Card Generator</title>
  <link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;700;800;900&family=Lato:ital,wght@0,300;0,400;0,700;1,300&display=swap" rel="stylesheet"/>
  <style>
    :root {
      --navy: #1a2744;
      --navy-light: #213060;
      --teal: #3bbfbf;
      --teal-light: #5dd4d4;
      --teal-dim: rgba(59,191,191,0.15);
      --white: #ffffff;
      --muted: #7a96b8;
    }

    *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      background: var(--White);
      font-family: 'Lato', sans-serif;
      color: var(--white);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 0 0 60px;
      overflow-x: hidden;
    }

    /* ── HERO HEADER ── */
    header {
      width: 100%;
      background: linear-gradient(135deg, #152035 0%, #1e3060 100%);
      padding: 36px 24px 32px;
      text-align: center;
      border-bottom: 2px solid rgba(59,191,191,0.25);
      position: relative;
      overflow: hidden;
    }

    header::before {
      content: '';
      position: absolute;
      top: -60px; right: -60px;
      width: 260px; height: 260px;
      background: radial-gradient(circle, rgba(59,191,191,0.15) 0%, transparent 70%);
      pointer-events: none;
    }

    header::after {
      content: '';
      position: absolute;
      bottom: -40px; left: -40px;
      width: 200px; height: 200px;
      background: radial-gradient(circle, rgba(59,191,191,0.1) 0%, transparent 70%);
      pointer-events: none;
    }

    .logo-row {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 16px;
      margin-bottom: 20px;
    }

    .logo-niaw {
      font-family: 'Lato', sans-serif;
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.5px;
      line-height: 1.5;
      color: rgba(255,255,255,0.85);
      text-transform: lowercase;
      border-right: 1.5px solid rgba(255,255,255,0.3);
      padding-right: 16px;
    }

    .logo-niaw span {
      display: block;
      font-size: 1rem;
      font-weight: 900;
      color: var(--white);
      letter-spacing: 0;
    }

    .logo-badge {
      background: var(--white);
      border-radius: 8px;
      padding: 6px 10px;
      display: flex;
      flex-direction: column;
      align-items: center;
      font-size: 0.65rem;
      font-weight: 700;
    }

    .logo-badge .more { color: var(--teal); font-size: 0.85rem; }
    .logo-badge .than { color: #e8532a; font-size: 0.7rem; }
    .logo-badge .inf  { color: var(--navy); font-size: 0.6rem; letter-spacing: 0.5px; }

    header h1 {
      font-family: 'Nunito', sans-serif;
      font-weight: 900;
      font-size: clamp(1.6rem, 5vw, 2.4rem);
      color: var(--white);
      margin-bottom: 8px;
      line-height: 1.1;
    }

    header h1 span { color: var(--teal); }

    header p {
      font-size: 0.95rem;
      color: var(--muted);
      font-weight: 300;
      letter-spacing: 0.3px;
    }

    /* ── MAIN LAYOUT ── */
    main {
      width: 100%;
      max-width: 960px;
      padding: 40px 24px 0;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 36px;
      align-items: start;
    }

    @media (max-width: 700px) {
      main { grid-template-columns: 1fr; }
    }

    /* ── FORM PANEL ── */
    .form-panel {
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    .section-title {
      font-family: 'Nunito', sans-serif;
      font-size: 1.15rem;
      font-weight: 800;
      color: var(--teal);
      margin-bottom: 4px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .field-label {
      display: block;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 1.2px;
      text-transform: uppercase;
      color: var(--teal);
      margin-bottom: 6px;
    }

    .field-input {
      width: 100%;
      background: rgba(59,191,191,0.08);
      border: 1.5px solid rgba(59,191,191,0.3);
      border-radius: 10px;
      color: var(--white);
      padding: 12px 16px;
      font-size: 1rem;
      font-family: 'Lato', sans-serif;
      outline: none;
      transition: border-color 0.2s, background 0.2s;
    }

    .field-input:focus {
      border-color: var(--teal);
      background: rgba(59,191,191,0.13);
    }

    .field-input::placeholder { color: rgba(255,255,255,0.25); }

    .upload-zone {
      width: 100%;
      background: rgba(59,191,191,0.06);
      border: 2px dashed rgba(59,191,191,0.4);
      border-radius: 12px;
      padding: 28px 16px;
      text-align: center;
      cursor: pointer;
      position: relative;
      transition: background 0.2s, border-color 0.2s;
    }

    .upload-zone:hover, .upload-zone.drag-over {
      background: rgba(59,191,191,0.14);
      border-color: var(--teal);
    }

    .upload-zone input[type="file"] {
      position: absolute;
      inset: 0;
      opacity: 0;
      cursor: pointer;
      width: 100%;
      height: 100%;
    }

    .upload-icon { font-size: 2.4rem; margin-bottom: 8px; }

    .upload-zone h3 {
      font-family: 'Nunito', sans-serif;
      font-weight: 800;
      font-size: 1rem;
      color: var(--white);
      margin-bottom: 4px;
    }

    .upload-zone p {
      font-size: 0.8rem;
      color: var(--muted);
    }

    .upload-filename {
      margin-top: 10px;
      font-size: 0.82rem;
      color: var(--teal-light);
      font-weight: 700;
      display: none;
    }

    .preview-thumb {
      width: 72px;
      height: 72px;
      border-radius: 50%;
      object-fit: cover;
      border: 2.5px solid var(--teal);
      margin: 10px auto 0;
      display: none;
    }

    /* Quote selector */
    .quote-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
    }

    .quote-btn {
      background: rgba(59,191,191,0.08);
      border: 1.5px solid rgba(59,191,191,0.25);
      border-radius: 8px;
      color: rgba(255,255,255,0.75);
      padding: 9px 10px;
      font-size: 0.75rem;
      font-family: 'Lato', sans-serif;
      cursor: pointer;
      text-align: left;
      line-height: 1.4;
      transition: all 0.15s;
    }

    .quote-btn:hover { border-color: var(--teal); color: var(--white); }
    .quote-btn.active {
      background: var(--teal-dim);
      border-color: var(--teal);
      color: var(--white);
      font-weight: 700;
    }

    .btn-generate {
      width: 100%;
      background: linear-gradient(135deg, var(--teal) 0%, #2aabab 100%);
      color: var(--navy);
      border: none;
      border-radius: 12px;
      padding: 15px;
      font-family: 'Nunito', sans-serif;
      font-weight: 900;
      font-size: 1.05rem;
      cursor: pointer;
      letter-spacing: 0.3px;
      transition: opacity 0.2s, transform 0.15s, box-shadow 0.2s;
      box-shadow: 0 6px 24px rgba(59,191,191,0.25);
    }

    .btn-generate:hover {
      opacity: 0.92;
      transform: translateY(-2px);
      box-shadow: 0 10px 30px rgba(59,191,191,0.35);
    }

    .btn-generate:active { transform: translateY(0); }

    /* ── PREVIEW PANEL ── */
    .preview-panel {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 16px;
    }

    .canvas-shell {
      width: 100%;
      max-width: 340px;
      border-radius: 18px;
      overflow: hidden;
      box-shadow: 0 24px 70px rgba(0,0,0,0.55);
      background: var(--navy);
      border: 1.5px solid rgba(59,191,191,0.2);
    }

    canvas {
      display: block;
      width: 100%;
      height: auto;
    }

    .action-row {
      display: flex;
      gap: 12px;
      width: 100%;
      max-width: 340px;
    }

    .btn-dl {
      flex: 1;
      background: transparent;
      border: 2px solid var(--teal);
      color: var(--teal);
      border-radius: 10px;
      padding: 11px;
      font-family: 'Nunito', sans-serif;
      font-weight: 800;
      font-size: 0.9rem;
      cursor: pointer;
      transition: background 0.2s, color 0.2s;
    }

    .btn-dl:hover { background: var(--teal); color: var(--navy); }

    .placeholder-card {
      width: 100%;
      max-width: 340px;
      aspect-ratio: 4/5;
      border-radius: 18px;
      border: 2px dashed rgba(59,191,191,0.25);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 12px;
      color: var(--muted);
      font-size: 0.85rem;
      background: rgba(59,191,191,0.03);
    }

    .placeholder-card .ph-icon { font-size: 3rem; opacity: 0.4; }

    footer {
      margin-top: 50px;
      text-align: center;
      font-size: 0.78rem;
      color: rgba(255,255,255,0.25);
      letter-spacing: 0.5px;
    }

    footer a { color: var(--teal); text-decoration: none; }
  </style>
</head>
<body>

<header>
  <div class="logo-row">
    <div class="logo-niaw">
      national<br>
      <span>infertility</span>
      awareness<br>week®
    </div>
    <div class="logo-badge">
      <span class="more">More</span>
      <span class="than">than</span>
      <span class="inf">INFERTILITY</span>
    </div>
  </div>
  <h1>Create Your <span>#MoreThan</span> Card</h1>
  <p>Upload your photo &amp; name to generate a personalized awareness card</p>
</header>

<main>

  <!-- LEFT: FORM -->
  <div class="form-panel">

    <div>
      <div class="section-title">✦ Your Details</div>
      <div style="margin-bottom:14px">
        <label class="field-label">Your Name</label>
        <input type="text" class="field-input" id="nameInput" placeholder="e.g. Sarah Johnson" />
      </div>
      <div>
        <label class="field-label">Your Photo</label>
        <div class="upload-zone" id="uploadZone">
          <input type="file" id="photoInput" accept="image/*" />
          <div class="upload-icon">📷</div>
          <h3>Click or drag to upload</h3>
          <p>JPG, PNG, WEBP supported</p>
          <img class="preview-thumb" id="previewThumb" alt="preview" />
          <div class="upload-filename" id="uploadFilename"></div>
        </div>
      </div>
    </div>

    <div>
      <div class="section-title">✦ Choose Your Message</div>
      <div class="quote-grid" id="quoteGrid">
        <button class="quote-btn active" data-quote="We are more than quiet supporters, we break the silence.">We are more than quiet supporters, we break the silence.</button>
        <button class="quote-btn" data-quote="We are more than statistics. We are fighters.">We are more than statistics. We are fighters.</button>
        <button class="quote-btn" data-quote="We are more than our diagnosis. We are hope.">We are more than our diagnosis. We are hope.</button>
        <button class="quote-btn" data-quote="We are more than waiting. We are warriors.">We are more than waiting. We are warriors.</button>
      </div>
    </div>

    <button class="btn-generate" onclick="generateCard()">✨ Generate My Awareness Card</button>

  </div>

  <!-- RIGHT: PREVIEW -->
  <div class="preview-panel">
    <div id="placeholderCard" class="placeholder-card">
      <div class="ph-icon">🎗️</div>
      <div>Your card preview will appear here</div>
    </div>
    <div class="canvas-shell" id="canvasShell" style="display:none">
      <canvas id="cardCanvas" width="680" height="850"></canvas>
    </div>
    <div class="action-row" id="actionRow" style="display:none">
      <button class="btn-dl" onclick="downloadCard()">⬇ Download PNG</button>
      <button class="btn-dl" onclick="shareCard()">🔗 Share</button>
    </div>
  </div>

</main>

<footer>
  <p>National Infertility Awareness Week® &nbsp;|&nbsp; <a href="https://www.infertilityawareness.org" target="_blank">infertilityawareness.org</a></p>
</footer>

<script>
  let uploadedImage = null;
  let selectedQuote = "We are more than quiet supporters, we break the silence.";

  // Quote selection
  document.querySelectorAll('.quote-btn').forEach(btn => {
    btn.addEventListener('click', () => {
      document.querySelectorAll('.quote-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      selectedQuote = btn.dataset.quote;
    });
  });

  // Photo upload
  const photoInput = document.getElementById('photoInput');
  const uploadZone = document.getElementById('uploadZone');

  photoInput.addEventListener('change', handleFile);

  uploadZone.addEventListener('dragover', e => { e.preventDefault(); uploadZone.classList.add('drag-over'); });
  uploadZone.addEventListener('dragleave', () => uploadZone.classList.remove('drag-over'));
  uploadZone.addEventListener('drop', e => {
    e.preventDefault();
    uploadZone.classList.remove('drag-over');
    const file = e.dataTransfer.files[0];
    if (file) processFile(file);
  });

  function handleFile(e) {
    const file = e.target.files[0];
    if (file) processFile(file);
  }

  function processFile(file) {
    document.getElementById('uploadFilename').style.display = 'block';
    document.getElementById('uploadFilename').textContent = '✓ ' + file.name;
    const reader = new FileReader();
    reader.onload = ev => {
      const img = new Image();
      img.onload = () => {
        uploadedImage = img;
        const thumb = document.getElementById('previewThumb');
        thumb.src = ev.target.result;
        thumb.style.display = 'block';
      };
      img.src = ev.target.result;
    };
    reader.readAsDataURL(file);
  }

  // Generate
  function generateCard() {
    const name = document.getElementById('nameInput').value.trim() || 'Your Name';
    const canvas = document.getElementById('cardCanvas');
    const ctx = canvas.getContext('2d');
    const W = 680, H = 850;

    // BG
    ctx.fillStyle = '#1a2744';
    ctx.fillRect(0, 0, W, H);

    // subtle noise texture
    for (let i = 0; i < 3000; i++) {
      ctx.fillStyle = `rgba(255,255,255,${Math.random() * 0.018})`;
      ctx.fillRect(Math.random()*W, Math.random()*H, 1, 1);
    }

    // Teal chevron >
    ctx.save();
    ctx.fillStyle = '#3bbfbf';
    const armThick = 115;
    const cLeft = 50;
    const tipX = W * 0.78;
    const midY = H * 0.43;
    const spanY = 290;

    ctx.beginPath();
    ctx.moveTo(cLeft, midY - spanY);               // top-left outer
    ctx.lineTo(tipX, midY - armThick * 0.5);        // top-right tip outer
    ctx.lineTo(tipX, midY + armThick * 0.5);        // bot-right tip outer
    ctx.lineTo(cLeft, midY + spanY);                // bot-left outer
    ctx.lineTo(cLeft, midY + spanY - armThick);     // bot-left inner
    ctx.lineTo(tipX - 22, midY + armThick * 0.5 - armThick); // inner tip bottom
    ctx.lineTo(tipX - 22, midY - armThick * 0.5 + armThick); // inner tip top
    ctx.lineTo(cLeft, midY - spanY + armThick);     // top-left inner
    ctx.closePath();
    ctx.fill();
    ctx.restore();

    // Overlay gradient on chevron for depth
    ctx.save();
    const grad = ctx.createLinearGradient(0, midY - spanY, W, midY + spanY);
    grad.addColorStop(0, 'rgba(0,0,0,0.18)');
    grad.addColorStop(0.5, 'rgba(0,0,0,0)');
    grad.addColorStop(1, 'rgba(0,0,0,0.22)');
    ctx.fillStyle = grad;
    ctx.beginPath();
    ctx.moveTo(cLeft, midY - spanY);
    ctx.lineTo(tipX, midY - armThick * 0.5);
    ctx.lineTo(tipX, midY + armThick * 0.5);
    ctx.lineTo(cLeft, midY + spanY);
    ctx.lineTo(cLeft, midY + spanY - armThick);
    ctx.lineTo(tipX - 22, midY + armThick * 0.5 - armThick);
    ctx.lineTo(tipX - 22, midY - armThick * 0.5 + armThick);
    ctx.lineTo(cLeft, midY - spanY + armThick);
    ctx.closePath();
    ctx.fill();
    ctx.restore();

    // Header logos
    ctx.save();
    ctx.fillStyle = 'rgba(255,255,255,0.9)';
    ctx.font = '700 13px Lato, sans-serif';
    ctx.textAlign = 'left';
    const lx = W - 240;
    ctx.fillText('national', lx, 66);
    ctx.font = '900 19px Nunito, sans-serif';
    ctx.fillStyle = '#ffffff';
    ctx.fillText('infertility', lx, 88);
    ctx.font = '400 14px Lato, sans-serif';
    ctx.fillStyle = 'rgba(255,255,255,0.8)';
    ctx.fillText('awareness week®', lx, 108);

    ctx.strokeStyle = 'rgba(255,255,255,0.35)';
    ctx.lineWidth = 1.5;
    ctx.beginPath(); ctx.moveTo(W - 130, 52); ctx.lineTo(W - 130, 118); ctx.stroke();

    ctx.fillStyle = '#f5f5f5';
    roundRect(ctx, W - 118, 50, 100, 70, 8);
    ctx.fillStyle = '#3bbfbf'; ctx.font = '900 13px Nunito'; ctx.textAlign = 'center';
    ctx.fillText('More', W - 68, 76);
    ctx.fillStyle = '#e8532a'; ctx.font = '700 10px Lato';
    ctx.fillText('than', W - 68, 89);
    ctx.fillStyle = '#1a2744'; ctx.font = '700 9px Lato';
    ctx.fillText('INFERTILITY', W - 68, 108);
    ctx.restore();

    // Quote text on chevron
    const quoteLines = wrapText(ctx, selectedQuote, 490, '700 28px Nunito, sans-serif');
    ctx.save();
    ctx.fillStyle = '#ffffff';
    ctx.textAlign = 'left';
    const ql = quoteLines.length;
    const qStartY = midY - (ql * 38) / 2 + 14;
    quoteLines.forEach((line, i) => {
      if (i === 0) {
        // Bold part: "We are more than"
        ctx.font = '900 28px Nunito, sans-serif';
        const boldPart = 'We are more than';
        if (line.startsWith(boldPart)) {
          ctx.fillText(boldPart, 80, qStartY + i * 40);
          ctx.font = '300 26px Lato, sans-serif';
          ctx.fillText(line.slice(boldPart.length), 80 + ctx.measureText(boldPart).width + 6, qStartY + i * 40);
        } else {
          ctx.font = '900 28px Nunito, sans-serif';
          ctx.fillText(line, 80, qStartY + i * 40);
        }
      } else {
        ctx.font = '300 italic 26px Lato, sans-serif';
        ctx.fillStyle = 'rgba(255,255,255,0.9)';
        ctx.fillText(line, 80, qStartY + i * 40);
      }
    });
    ctx.restore();

    // Photo circle
    const pX = W * 0.28, pY = H * 0.73, pR = 82;
    ctx.save();
    // Glow ring
    ctx.shadowColor = 'rgba(59,191,191,0.5)';
    ctx.shadowBlur = 18;
    ctx.beginPath();
    ctx.arc(pX, pY, pR + 5, 0, Math.PI*2);
    ctx.strokeStyle = '#3bbfbf';
    ctx.lineWidth = 3.5;
    ctx.stroke();
    ctx.restore();

    ctx.save();
    ctx.beginPath();
    ctx.arc(pX, pY, pR, 0, Math.PI*2);
    ctx.clip();
    if (uploadedImage) {
      const { naturalWidth: iw, naturalHeight: ih } = uploadedImage;
      const side = Math.min(iw, ih);
      const sx = (iw - side) / 2, sy = (ih - side) / 2;
      ctx.drawImage(uploadedImage, sx, sy, side, side, pX - pR, pY - pR, pR*2, pR*2);
    } else {
      ctx.fillStyle = 'rgba(59,191,191,0.18)';
      ctx.fillRect(pX - pR, pY - pR, pR*2, pR*2);
      ctx.fillStyle = 'rgba(255,255,255,0.35)';
      ctx.font = '56px sans-serif';
      ctx.textAlign = 'center';
      ctx.fillText('👤', pX, pY + 20);
    }
    ctx.restore();

    // Name
    ctx.save();
    ctx.fillStyle = '#ffffff';
    ctx.font = '900 34px Nunito, sans-serif';
    ctx.textAlign = 'left';
    ctx.fillText(name, pX + pR + 22, pY - 8);
    ctx.font = '300 15px Lato, sans-serif';
    ctx.fillStyle = 'rgba(59,191,191,0.9)';
    ctx.fillText('Infertility Awareness Supporter', pX + pR + 22, pY + 18);
    ctx.restore();

    // Footer
    ctx.save();
    ctx.fillStyle = '#ffffff';
    ctx.font = '900 40px Nunito, sans-serif';
    ctx.textAlign = 'right';
    ctx.fillText('#MoreThan', W - 30, H - 50);
    ctx.font = '400 14px Lato, sans-serif';
    ctx.fillStyle = 'rgba(255,255,255,0.45)';
    ctx.fillText('INFERTILITYAWARENESS.ORG', W - 30, H - 25);
    ctx.restore();

    document.getElementById('placeholderCard').style.display = 'none';
    document.getElementById('canvasShell').style.display = 'block';
    document.getElementById('actionRow').style.display = 'flex';
  }

  function wrapText(ctx, text, maxWidth, font) {
    ctx.font = font;
    const words = text.split(' ');
    const lines = [];
    let current = '';
    for (const word of words) {
      const test = current ? current + ' ' + word : word;
      if (ctx.measureText(test).width > maxWidth && current) {
        lines.push(current);
        current = word;
      } else {
        current = test;
      }
    }
    if (current) lines.push(current);
    return lines;
  }

  function roundRect(ctx, x, y, w, h, r) {
    ctx.beginPath();
    ctx.moveTo(x+r, y);
    ctx.lineTo(x+w-r, y); ctx.quadraticCurveTo(x+w, y, x+w, y+r);
    ctx.lineTo(x+w, y+h-r); ctx.quadraticCurveTo(x+w, y+h, x+w-r, y+h);
    ctx.lineTo(x+r, y+h); ctx.quadraticCurveTo(x, y+h, x, y+h-r);
    ctx.lineTo(x, y+r); ctx.quadraticCurveTo(x, y, x+r, y);
    ctx.closePath(); ctx.fill();
  }

  function downloadCard() {
    const canvas = document.getElementById('cardCanvas');
    const a = document.createElement('a');
    a.download = 'morethan-awareness-card.png';
    a.href = canvas.toDataURL('image/png');
    a.click();
  }

  async function shareCard() {
    const canvas = document.getElementById('cardCanvas');
    canvas.toBlob(async blob => {
      if (navigator.share && navigator.canShare({ files: [new File([blob], 'card.png', { type: 'image/png' })] })) {
        try {
          await navigator.share({
            title: '#MoreThan Infertility Awareness',
            text: 'Join me in raising awareness for infertility. #MoreThan',
            files: [new File([blob], 'morethan-card.png', { type: 'image/png' })]
          });
        } catch (e) { downloadCard(); }
      } else {
        downloadCard();
      }
    });
  }
</script>
</body>
</html>
