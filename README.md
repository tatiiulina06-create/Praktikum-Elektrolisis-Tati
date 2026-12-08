<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Virtual Lab Sel Elektrolisis — Bebas Eksplorasi</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --card-inner: #0f172a;
      --border: #334155;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --cathode: #f43f5e;
      --anode: #3b82f6;
      --success: #10b981;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
    }

    body {
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding: 1.5rem 1rem;
    }

    .container {
      max-width: 1120px;
      margin: 0 auto;
    }

    header {
      text-align: center;
      margin-bottom: 1.75rem;
    }

    header h1 {
      font-size: 1.95rem;
      color: var(--accent);
      margin-bottom: 0.35rem;
    }

    header p {
      color: var(--muted);
      font-size: 0.95rem;
    }

    .mode-tabs {
      display: flex;
      justify-content: center;
      gap: 0.75rem;
      margin-bottom: 1.25rem;
    }

    .tab-btn {
      background: var(--card);
      color: var(--muted);
      border: 1px solid var(--border);
      padding: 0.6rem 1.2rem;
      border-radius: 999px;
      font-weight: 600;
      cursor: pointer;
      transition: 0.2s;
    }

    .tab-btn.active {
      background: var(--accent);
      color: #0f172a;
      border-color: var(--accent);
    }

    .main-grid {
      display: grid;
      grid-template-columns: 1fr 1.15fr;
      gap: 1.5rem;
    }

    @media (max-width: 860px) {
      .main-grid {
        grid-template-columns: 1fr;
      }
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 1.4rem;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.25);
    }

    .card h2 {
      font-size: 1.15rem;
      color: var(--accent);
      border-bottom: 1px solid var(--border);
      padding-bottom: 0.5rem;
      margin-bottom: 1rem;
    }

    .form-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 0.9rem;
    }

    @media (max-width: 520px) {
      .form-grid {
        grid-template-columns: 1fr;
      }
    }

    .control-group {
      display: flex;
      flex-direction: column;
      gap: 0.35rem;
      margin-bottom: 0.9rem;
    }

    label {
      font-size: 0.8rem;
      font-weight: 700;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    select, input[type="text"], input[type="color"] {
      background: var(--card-inner);
      color: var(--text);
      border: 1px solid var(--border);
      padding: 0.65rem 0.85rem;
      border-radius: 8px;
      font-size: 0.95rem;
      width: 100%;
    }

    input[type="color"] {
      height: 42px;
      padding: 4px;
      cursor: pointer;
    }

    .btn-row {
      display: flex;
      gap: 0.75rem;
      margin-top: 0.5rem;
    }

    button.action-btn {
      flex: 1;
      padding: 0.75rem 1rem;
      border: none;
      border-radius: 8px;
      font-weight: 700;
      font-size: 0.95rem;
      cursor: pointer;
      transition: 0.2s;
    }

    .btn-start {
      background: var(--success);
      color: #052e16;
    }

    .btn-start:hover {
      background: #34d399;
    }

    .btn-reset {
      background: #475569;
      color: var(--text);
    }

    .btn-reset:hover {
      background: #64748b;
    }

    /* Visual Tabung U */
    .lab-stage {
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 0.5rem 0 1rem;
    }

    .battery {
      display: flex;
      align-items: center;
      gap: 0.75rem;
      background: #334155;
      padding: 0.45rem 1.2rem;
      border-radius: 8px;
      font-weight: 700;
      font-size: 0.9rem;
      border: 1px solid #475569;
    }

    .pole-neg { color: #fb7185; }
    .pole-pos { color: #60a5fa; }

    .u-tube-wrapper {
      position: relative;
      width: 290px;
      height: 255px;
      margin-top: 0.5rem;
    }

    .wire-left, .wire-right {
      position: absolute;
      top: -10px;
      width: 3px;
      height: 45px;
    }
    .wire-left { left: 62px; background: var(--cathode); }
    .wire-right { right: 62px; background: var(--anode); }

    .electrode {
      position: absolute;
      top: 28px;
      width: 15px;
      height: 115px;
      background: #334155;
      border: 1px solid rgba(255,255,255,0.25);
      border-radius: 4px;
      z-index: 3;
      transition: all 2.5s ease;
    }
    .electrode.cathode { left: 56px; }
    .electrode.anode { right: 56px; }

    .electrode-tag {
      position: absolute;
      top: 4px;
      font-size: 0.74rem;
      font-weight: 700;
      padding: 2px 7px;
      border-radius: 5px;
    }
    .tag-cat { left: 6px; background: rgba(244, 63, 94, 0.2); color: #fda4af; }
    .tag-ano { right: 6px; background: rgba(59, 130, 246, 0.2); color: #93c5fd; }

    .u-tube {
      position: absolute;
      top: 52px;
      left: 35px;
      width: 220px;
      height: 185px;
      border: 4px solid rgba(255, 255, 255, 0.35);
      border-top: none;
      border-radius: 0 0 110px 110px;
      overflow: hidden;
      display: flex;
      background: rgba(255, 255, 255, 0.03);
    }

    .u-tube-inner {
      position: absolute;
      top: 0;
      left: 60px;
      width: 92px;
      height: 112px;
      background: var(--card);
      border: 4px solid rgba(255, 255, 255, 0.35);
      border-top: none;
      border-radius: 0 0 46px 46px;
      z-index: 2;
    }

    .solution-half {
      width: 50%;
      height: 100%;
      transition: background-color 2.5s ease;
    }

    .metal-deposit {
      position: absolute;
      bottom: 0;
      left: -2px;
      width: 17px;
      height: 0%;
      border-radius: 3px;
      transition: height 2.5s ease, background-color 1s ease;
    }

    .bubbles {
      position: absolute;
      top: 56px;
      width: 42px;
      height: 85px;
      pointer-events: none;
      z-index: 4;
      opacity: 0;
      transition: opacity 0.4s ease;
    }
    .bubbles.cat-b { left: 42px; }
    .bubbles.ano-b { right: 42px; }
    .bubbles.active { opacity: 1; }

    .bubble {
      position: absolute;
      bottom: 0;
      width: 6px;
      height: 6px;
      background: rgba(255, 255, 255, 0.85);
      border-radius: 50%;
      animation: rise 1.4s infinite ease-in;
    }
    .bubble:nth-child(1) { left: 8px; animation-delay: 0s; }
    .bubble:nth-child(2) { left: 20px; animation-delay: 0.35s; width: 8px; height: 8px; }
    .bubble:nth-child(3) { left: 28px; animation-delay: 0.7s; }
    .bubble:nth-child(4) { left: 14px; animation-delay: 1.05s; }

    @keyframes rise {
      0% { transform: translateY(0) scale(0.7); opacity: 0.95; }
      100% { transform: translateY(-78px) scale(1.25); opacity: 0; }
    }

    .obs-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 0.75rem;
      margin-top: 0.5rem;
    }

    .obs-box {
      background: var(--card-inner);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 0.85rem;
      font-size: 0.88rem;
    }

    .swatch {
      display: inline-block;
      width: 12px;
      height: 12px;
      border-radius: 50%;
      margin-right: 6px;
      vertical-align: middle;
      border: 1px solid rgba(255, 255, 255, 0.5);
    }

    .rx-box {
      background: var(--card-inner);
      border-left: 4px solid var(--accent);
      padding: 0.8rem 1rem;
      border-radius: 6px;
      margin-bottom: 0.8rem;
    }
    .rx-box.cat { border-left-color: var(--cathode); }
    .rx-box.ano { border-left-color: var(--anode); }
    .rx-box.tot { border-left-color: var(--success); }

    .rx-label {
      font-size: 0.75rem;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--muted);
      margin-bottom: 0.2rem;
    }

    .rx-formula {
      font-family: 'Courier New', Courier, monospace;
      font-size: 1rem;
      font-weight: 700;
      color: #fde047;
      word-break: break-word;
    }

    .hidden {
      display: none !important;
    }

    .badge-info {
      display: inline-block;
      background: rgba(56, 189, 248, 0.15);
      color: var(--accent);
      padding: 0.25rem 0.6rem;
      border-radius: 6px;
      font-size: 0.8rem;
      font-weight: 600;
      margin-bottom: 0.75rem;
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>⚗️ Virtual Lab: Praktikum Sel Elektrolisis</h1>
      <p>Bebas Atur Larutan, Jenis Elektroda (Inert / Aktif), dan Indikator Warna Sesuai Keinginanmu!</p>
    </header>

    <div class="mode-tabs">
      <button class="tab-btn active" id="tabAuto" onclick="switchMode('auto')">🧪 Mode Kombinasi Bebas (Otomatis)</button>
      <button class="tab-btn" id="tabCustom" onclick="switchMode('custom')">✏️ Mode Custom Input (Tulis Sendiri)</button>
    </div>

    <div class="main-grid">
      <!-- PANEL KIRI: KONTROL -->
      <div class="card">
        <h2>⚙️ Konfigurasi Praktikum</h2>

        <!-- MODE OTOMATIS TANPA BATASAN KOMBINASI -->
        <div id="autoPanel">
          <span class="badge-info">💡 Bebas pasangkan Kation, Anion, Elektroda & Indikator apa saja!</span>

          <div class="form-grid">
            <div class="control-group">
              <label for="cationSelect">Kation (Ion Positif)</label>
              <select id="cationSelect" onchange="updateSimulationPreview()">
                <option value="Na">Na⁺ (Natrium - Gol IA)</option>
                <option value="K">K⁺ (Kalium - Gol IA)</option>
                <option value="Ca">Ca²⁺ (Kalsium - Gol IIA)</option>
                <option value="Mg">Mg²⁺ (Magnesium - Gol IIA)</option>
                <option value="Al">Al³⁺ (Aluminium - Gol IIIA)</option>
                <option value="H">H⁺ (Asam Kuat)</option>
                <option value="Zn">Zn²⁺ (Seng)</option>
                <option value="Fe">Fe²⁺ (Besi II)</option>
                <option value="Ni">Ni²⁺ (Nikel)</option>
                <option value="Cu">Cu²⁺ (Tembaga II)</option>
                <option value="Ag">Ag⁺ (Perak)</option>
                <option value="Au">Au³⁺ (Emas III)</option>
              </select>
            </div>

            <div class="control-group">
              <label for="anionSelect">Anion (Ion Negatif)</label>
              <select id="anionSelect" onchange="updateSimulationPreview()">
                <option value="Cl">Cl⁻ (Klorida - Halida)</option>
                <option value="Br">Br⁻ (Bromida - Halida)</option>
                <option value="I">I⁻ (Iodida - Halida)</option>
                <option value="OH">OH⁻ (Hidroksida - Basa)</option>
                <option value="SO4">SO₄²⁻ (Sulfat - Sisa Asam Oksi)</option>
                <option value="NO3">NO₃⁻ (Nitrat - Sisa Asam Oksi)</option>
                <option value="CO3">CO₃²⁻ (Karbonat - Sisa Asam Oksi)</option>
                <option value="PO4">PO₄³⁻ (Fosfat - Sisa Asam Oksi)</option>
              </select>
            </div>
          </div>

          <div class="form-grid">
            <div class="control-group">
              <label for="cathodeElSelect">Elektroda Katoda (-)</label>
              <select id="cathodeElSelect" onchange="updateSimulationPreview()">
                <option value="C">Karbon / Grafit (C) — Inert</option>
                <option value="Pt">Platina (Pt) — Inert</option>
                <option value="Au_el">Emas (Au) — Inert</option>
                <option value="Cu_el">Tembaga (Cu)</option>
                <option value="Fe_el">Besi (Fe)</option>
                <option value="Zn_el">Seng (Zn)</option>
                <option value="Ag_el">Perak (Ag)</option>
              </select>
            </div>

            <div class="control-group">
              <label for="anodeElSelect">Elektroda Anoda (+)</label>
              <select id="anodeElSelect" onchange="updateSimulationPreview()">
                <option value="C">Karbon / Grafit (C) — Inert</option>
                <option value="Pt">Platina (Pt) — Inert</option>
                <option value="Au_el">Emas (Au) — Inert</option>
                <option value="Cu_el">Tembaga (Cu) — Aktif</option>
                <option value="Fe_el">Besi (Fe) — Aktif</option>
                <option value="Zn_el">Seng (Zn) — Aktif</option>
                <option value="Ag_el">Perak (Ag) — Aktif</option>
                <option value="Ni_el">Nikel (Ni) — Aktif</option>
              </select>
            </div>
          </div>

          <div class="form-grid">
            <div class="control-group">
              <label for="stateSelect">Wujud Elektrolit</label>
              <select id="stateSelect" onchange="updateSimulationPreview()">
                <option value="aq">Larutan (aq) — Mengandung Air (H₂O)</option>
                <option value="l">Lelehan / Leburan (l) — Tanpa Air</option>
              </select>
            </div>

            <div class="control-group">
              <label for="indicatorSelect">Jenis Indikator</label>
              <select id="indicatorSelect" onchange="updateSimulationPreview()">
                <option value="pp">Fenolftalein (PP)</option>
                <option value="amilum">Amilum / Kanji</option>
                <option value="lakmus_merah">Lakmus Merah</option>
                <option value="lakmus_biru">Lakmus Biru</option>
                <option value="universal">Indikator Universal</option>
                <option value="btb">Bromtimol Biru (BTB)</option>
                <option value="none">Tanpa Indikator (Warna Alami)</option>
              </select>
            </div>
          </div>
        </div>

        <!-- MODE CUSTOM INPUT BEBAS -->
        <div id="customPanel" class="hidden">
          <span class="badge-info">✏️ Tulis sendiri larutan, elektroda, persamaan reaksi & warnanya!</span>

          <div class="form-grid">
            <div class="control-group">
              <label>Nama Larutan & Indikator</label>
              <input type="text" id="custTitle" value="Larutan MgBr₂ + Indikator PP" />
            </div>
            <div class="control-group">
              <label>Jenis Elektroda (Katoda / Anoda)</label>
              <input type="text" id="custElectrode" value="Karbon (C) / Platina (Pt)" />
            </div>
          </div>

          <div class="control-group">
            <label>Persamaan Reaksi di Katoda (-)</label>
            <input type="text" id="custCatRx" value="2H₂O(l) + 2e⁻ → H₂(g) + 2OH⁻(aq)" />
          </div>

          <div class="control-group">
            <label>Persamaan Reaksi di Anoda (+)</label>
            <input type="text" id="custAnoRx" value="2Br⁻(aq) → Br₂(aq) + 2e⁻" />
          </div>

          <div class="control-group">
            <label>Reaksi Sel Total</label>
            <input type="text" id="custTotRx" value="2H₂O(l) + 2Br⁻(aq) → H₂(g) + Br₂(aq) + 2OH⁻(aq)" />
          </div>

          <div class="form-grid">
            <div class="control-group">
              <label>Warna Awal Larutan</label>
              <input type="color" id="custInitColor" value="#cbd5e1" />
            </div>
            <div class="control-group">
              <label>Warna Akhir Katoda (-)</label>
              <input type="color" id="custCatColor" value="#ec4899" />
            </div>
          </div>

          <div class="form-grid">
            <div class="control-group">
              <label>Warna Akhir Anoda (+)</label>
              <input type="color" id="custAnoColor" value="#d97706" />
            </div>
            <div class="control-group">
              <label>Efek Visual Tambahan</label>
              <select id="custEffect">
                <option value="both_gas">Gelembung Gas di Katoda & Anoda</option>
                <option value="cat_gas">Gelembung Gas di Katoda Saja</option>
                <option value="ano_gas">Gelembung Gas di Anoda Saja</option>
                <option value="deposit_cat">Endapan Logam di Katoda + Gas Anoda</option>
                <option value="none">Perubahan Warna Saja</option>
              </select>
            </div>
          </div>
        </div>

        <div class="btn-row">
          <button class="action-btn btn-start" onclick="runElectrolysis()">⚡ Alirkan Arus DC</button>
          <button class="action-btn btn-reset" onclick="resetSimulation()">🔄 Reset</button>
        </div>
      </div>

      <!-- PANEL KANAN: VISUAL TABUNG U & REAKSI -->
      <div class="card">
        <h2 id="simHeaderTitle">🧪 Simulasi Tabung U & Reaksi Redoks</h2>

        <div class="lab-stage">
          <div class="battery">
            <span class="pole-neg">[-] Katoda</span>
            <span>| 🔋 Sumber DC |</span>
            <span class="pole-pos">[+] Anoda</span>
          </div>

          <div class="u-tube-wrapper">
            <div class="wire-left"></div>
            <div class="wire-right"></div>

            <span class="electrode-tag tag-cat" id="tagCat">Katoda (C)</span>
            <span class="electrode-tag tag-ano" id="tagAno">Anoda (C)</span>

            <div class="electrode cathode" id="rodCat">
              <div class="metal-deposit" id="depositCat"></div>
            </div>
            <div class="electrode anode" id="rodAno"></div>

            <div class="bubbles cat-b" id="bubblesCat">
              <div class="bubble"></div><div class="bubble"></div>
              <div class="bubble"></div><div class="bubble"></div>
            </div>
            <div class="bubbles ano-b" id="bubblesAno">
              <div class="bubble"></div><div class="bubble"></div>
              <div class="bubble"></div><div class="bubble"></div>
            </div>

            <div class="u-tube">
              <div class="solution-half" id="solCat"></div>
              <div class="solution-half" id="solAno"></div>
              <div class="u-tube-inner"></div>
            </div>
          </div>
        </div>

        <div class="obs-grid">
          <div class="obs-box">
            <strong>Pengamatan Katoda (-):</strong><br />
            <span class="swatch" id="swatchCat"></span>
            <span id="obsCat">-</span>
          </div>
          <div class="obs-box">
            <strong>Pengamatan Anoda (+):</strong><br />
            <span class="swatch" id="swatchAno"></span>
            <span id="obsAno">-</span>
          </div>
        </div>

        <div style="margin-top: 1rem;">
          <div class="rx-box">
            <div class="rx-label">Reaksi Ionisasi / Elektrolit</div>
            <div class="rx-formula" id="rxIon">-</div>
          </div>
          <div class="rx-box cat">
            <div class="rx-label">Katoda (-) — Reduksi</div>
            <div class="rx-formula" id="rxCat">-</div>
          </div>
          <div class="rx-box ano">
            <div class="rx-label">Anoda (+) — Oksidasi</div>
            <div class="rx-formula" id="rxAno">-</div>
          </div>
          <div class="rx-box tot">
            <div class="rx-label">Reaksi Sel Total</div>
            <div class="rx-formula" id="rxTot">-</div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    let currentMode = "auto";
    let isFlowing = false;

    const cationData = {
      Na: { symbol: "Na⁺", charge: 1, activeMetal: true, solid: "Na(s)", color: null, depositColor: "#cbd5e1" },
      K:  { symbol: "K⁺",  charge: 1, activeMetal: true, solid: "K(s)",  color: null, depositColor: "#cbd5e1" },
      Ca: { symbol: "Ca²⁺",charge: 2, activeMetal: true, solid: "Ca(s)", color: null, depositColor: "#cbd5e1" },
      Mg: { symbol: "Mg²⁺",charge: 2, activeMetal: true, solid: "Mg(s)", color: null, depositColor: "#cbd5e1" },
      Al: { symbol: "Al³⁺",charge: 3, activeMetal: true, solid: "Al(s)", color: null, depositColor: "#cbd5e1" },
      H:  { symbol: "H⁺",  charge: 1, isHydrogen: true,  solid: "H₂(g)", color: null },
      Zn: { symbol: "Zn²⁺",charge: 2, activeMetal: false, solid: "Zn(s)", color: null, depositColor: "#94a3b8" },
      Fe: { symbol: "Fe²⁺",charge: 2, activeMetal: false, solid: "Fe(s)", color: "rgba(134, 239, 172, 0.35)", depositColor: "#475569" },
      Ni: { symbol: "Ni²⁺",charge: 2, activeMetal: false, solid: "Ni(s)", color: "rgba(52, 211, 153, 0.4)",  depositColor: "#94a3b8" },
      Cu: { symbol: "Cu²⁺",charge: 2, activeMetal: false, solid: "Cu(s)", color: "rgba(56, 189, 248, 0.45)", depositColor: "#b45309" },
      Ag: { symbol: "Ag⁺", charge: 1, activeMetal: false, solid: "Ag(s)", color: null, depositColor: "#e2e8f0" },
      Au: { symbol: "Au³⁺",charge: 3, activeMetal: false, solid: "Au(s)", color: "rgba(250, 204, 21, 0.35)", depositColor: "#eab308" }
    };

    const anionData = {
      Cl:  { symbol: "Cl⁻",   charge: 1, type: "halide", oxRx: "2Cl⁻(aq) → Cl₂(g) + 2e⁻", prodColor: "rgba(253, 224, 71, 0.3)", gas: true, desc: "Terbentuk gelembung gas Cl₂ (klorin)." },
      Br:  { symbol: "Br⁻",   charge: 1, type: "halide", oxRx: "2Br⁻(aq) → Br₂(aq) + 2e⁻", prodColor: "rgba(217, 119, 6, 0.7)",  gas: false, desc: "Larutan berubah jingga kecokelatan karena terbentuk Br₂." },
      I:   { symbol: "I⁻",    charge: 1, type: "iodide", oxRx: "2I⁻(aq) → I₂(aq) + 2e⁻",  prodColor: "rgba(146, 64, 14, 0.85)", gas: false, desc: "Larutan berubah cokelat karena terbentuk molekul I₂." },
      OH:  { symbol: "OH⁻",   charge: 1, type: "oh",     oxRx: "4OH⁻(aq) → O₂(g) + 2H₂O(l) + 4e⁻", prodColor: null, gas: true, desc: "Terbentuk gelembung gas O₂ di anoda." },
      SO4: { symbol: "SO₄²⁻", charge: 2, type: "oxy",    oxRx: "2H₂O(l) → O₂(g) + 4H⁺(aq) + 4e⁻", prodColor: null, gas: true, desc: "Anion sisa asam oksi tidak teroksidasi; air teroksidasi menghasilkan gas O₂ dan ion H⁺ (asam)." },
      NO3: { symbol: "NO₃⁻",  charge: 1, type: "oxy",    oxRx: "2H₂O(l) → O₂(g) + 4H⁺(aq) + 4e⁻", prodColor: null, gas: true, desc: "Ion NO₃⁻ tidak teroksidasi; air menghasilkan gas O₂ dan H⁺ (asam)." },
      CO3: { symbol: "CO₃²⁻", charge: 2, type: "oxy",    oxRx: "2H₂O(l) → O₂(g) + 4H⁺(aq) + 4e⁻", prodColor: null, gas: true, desc: "Ion CO₃²⁻ tidak teroksidasi; air menghasilkan gas O₂ dan H⁺ (asam)." },
      PO4: { symbol: "PO₄³⁻", charge: 3, type: "oxy",    oxRx: "2H₂O(l) → O₂(g) + 4H⁺(aq) + 4e⁻", prodColor: null, gas: true, desc: "Ion PO₄³⁻ tidak teroksidasi; air menghasilkan gas O₂ dan H⁺ (asam)." }
    };

    const electrodeColors = {
      C: "#1e293b",
      Pt: "#94a3b8",
      Au_el: "#eab308",
      Cu_el: "#b45309",
      Fe_el: "#475569",
      Zn_el: "#64748b",
      Ag_el: "#cbd5e1",
      Ni_el: "#9ca3af"
    };

    const activeAnodeRx = {
      Cu_el: { rx: "Cu(s) → Cu²⁺(aq) + 2e⁻", color: "rgba(56, 189, 248, 0.55)", desc: "Anoda tembaga (aktif) teroksidasi larut menjadi ion Cu²⁺ (berwarna biru)." },
      Fe_el: { rx: "Fe(s) → Fe²⁺(aq) + 2e⁻", color: "rgba(134, 239, 172, 0.45)", desc: "Anoda besi (aktif) teroksidasi larut menjadi ion Fe²⁺ (hijau pucat)." },
      Zn_el: { rx: "Zn(s) → Zn²⁺(aq) + 2e⁻", color: null, desc: "Anoda seng (aktif) teroksidasi larut menjadi ion Zn²⁺ (tak berwarna)." },
      Ag_el: { rx: "Ag(s) → Ag⁺(aq) + e⁻",   color: null, desc: "Anoda perak (aktif) teroksidasi larut menjadi ion Ag⁺." },
      Ni_el: { rx: "Ni(s) → Ni²⁺(aq) + 2e⁻", color: "rgba(52, 211, 153, 0.5)", desc: "Anoda nikel (aktif) teroksidasi larut menjadi ion Ni²⁺ (hijau)." }
    };

    function switchMode(mode) {
      currentMode = mode;
      document.getElementById("tabAuto").classList.toggle("active", mode === "auto");
      document.getElementById("tabCustom").classList.toggle("active", mode === "custom");
      document.getElementById("autoPanel").classList.toggle("hidden", mode !== "auto");
      document.getElementById("customPanel").classList.toggle("hidden", mode !== "custom");
      updateSimulationPreview();
    }

    function getIndicatorColor(indicator, pHState, hasIodine, baseSolutionColor) {
      const neutral = baseSolutionColor || "rgba(226, 232, 240, 0.25)";
      if (indicator === "amilum") {
        if (hasIodine) return "rgba(30, 27, 75, 0.92)";
        return neutral;
      }
      if (indicator === "pp") {
        if (pHState === "base") return "rgba(236, 72, 153, 0.78)";
        return neutral;
      }
      if (indicator === "lakmus_merah") {
        if (pHState === "base") return "rgba(59, 130, 246, 0.78)";
        return "rgba(239, 68, 68, 0.65)";
      }
      if (indicator === "lakmus_biru") {
        if (pHState === "acid") return "rgba(239, 68, 68, 0.78)";
        return "rgba(59, 130, 246, 0.65)";
      }
      if (indicator === "universal") {
        if (pHState === "base") return "rgba(124, 58, 237, 0.82)";
        if (pHState === "acid") return "rgba(239, 68, 68, 0.82)";
        return "rgba(16, 185, 129, 0.55)";
      }
      if (indicator === "btb") {
        if (pHState === "base") return "rgba(37, 99, 235, 0.8)";
        if (pHState === "acid") return "rgba(250, 204, 21, 0.8)";
        return "rgba(16, 185, 129, 0.55)";
      }
      return neutral;
    }

    function computeAutoExperiment() {
      const catKey = document.getElementById("cationSelect").value;
      const anoKey = document.getElementById("anionSelect").value;
      const catEl = document.getElementById("cathodeElSelect").value;
      const anoEl = document.getElementById("anodeElSelect").value;
      const state = document.getElementById("stateSelect").value;
      const ind = document.getElementById("indicatorSelect").value;

      const cat = cationData[catKey];
      const ano = anionData[anoKey];

      const catElName = catEl.replace("_el", "");
      const anoElName = anoEl.replace("_el", "");
      document.getElementById("tagCat").textContent = `Katoda (${catElName})`;
      document.getElementById("tagAno").textContent = `Anoda (${anoElName})`;
      document.getElementById("rodCat").style.backgroundColor = electrodeColors[catEl];
      document.getElementById("rodAno").style.backgroundColor = electrodeColors[anoEl];

      let initPH = "neutral";
      if (catKey === "H" && anoKey !== "OH") initPH = "acid";
      if (anoKey === "OH" && catKey !== "H") initPH = "base";
      const baseColor = cat.color || "rgba(226, 232, 240, 0.25)";
      const initColor = getIndicatorColor(ind, initPH, false, baseColor);

      const ionRx = `${cat.symbol.replace(/[⁺²³]/g, "")}${ano.symbol.replace(/[⁻²³]/g, "")}(${state}) → ${cat.symbol}(${state}) + ${ano.symbol}(${state})`;

      let catRx = "";
      let catGas = false;
      let catDeposit = false;
      let catDepositColor = "#b45309";
      let catPH = initPH;
      let catDesc = "";

      if (state === "l") {
        if (cat.isHydrogen) {
          catRx = "2H⁺(l) + 2e⁻ → H₂(g)";
          catGas = true;
          catDesc = "Pada lelehan asam, ion H⁺ tereduksi menjadi gelembung gas H₂.";
        } else {
          catRx = `${cat.symbol}(l) + ${cat.charge === 1 ? "" : cat.charge}e⁻ → ${cat.solid}`;
          catDeposit = true;
          catDepositColor = cat.depositColor;
          catDesc = `Karena berupa lelehan (tanpa air), kation ${cat.symbol} langsung tereduksi membentuk endapan logam ${cat.solid}.`;
        }
      } else {
        if (cat.activeMetal) {
          catRx = "2H₂O(l) + 2e⁻ → H₂(g) + 2OH⁻(aq)";
          catGas = true;
          catPH = "base";
          catDesc = `Kation ${cat.symbol} tidak tereduksi di dalam air, sehingga H₂O tereduksi menghasilkan gas H₂ dan ion OH⁻ (bersifat basa).`;
        } else if (cat.isHydrogen) {
          catRx = "2H⁺(aq) + 2e⁻ → H₂(g)";
          catGas = true;
          catPH = "neutral";
          catDesc = "Ion H⁺ dari asam tereduksi langsung menghasilkan gelembung gas H₂.";
        } else {
          catRx = `${cat.symbol}(aq) + ${cat.charge === 1 ? "" : cat.charge}e⁻ → ${cat.solid}`;
          catDeposit = true;
          catDepositColor = cat.depositColor;
          catDesc = `Kation logam ${cat.symbol} tereduksi membentuk endapan logam ${cat.solid} yang menempel pada katoda.`;
        }
      }

      let anoRx = "";
      let anoGas = false;
      let anoPH = initPH;
      let hasIodine = false;
      let anoDesc = "";
      let anoCustomColor = null;

      const isInertAnode = (anoEl === "C" || anoEl === "Pt" || anoEl === "Au_el");

      if (!isInertAnode) {
        const act = activeAnodeRx[anoEl];
        anoRx = act.rx;
        anoDesc = act.desc;
        anoCustomColor = act.color;
      } else {
        if (state === "l" && ano.type === "oxy") {
          anoRx = `Oksidasi langsung anion ${ano.symbol}(l) (suhu tinggi)`;
          anoGas = true;
          anoDesc = `Pada lelehan garam oksi, anion ${ano.symbol} teroksidasi langsung tanpa air.`;
        } else {
          anoRx = ano.oxRx;
          anoGas = ano.gas;
          anoDesc = ano.desc;
          if (ano.type === "iodide") hasIodine = true;
          if (ano.type === "oxy" && state === "aq") anoPH = "acid";
          if (ano.prodColor) anoCustomColor = ano.prodColor;
        }
      }

      let catFinalColor = getIndicatorColor(ind, catPH, false, catDeposit && cat.color ? "rgba(226, 232, 240, 0.25)" : baseColor);
      let anoFinalColor = anoCustomColor
        ? (ind === "amilum" && hasIodine ? getIndicatorColor(ind, anoPH, true, baseColor) : anoCustomColor)
        : getIndicatorColor(ind, anoPH, hasIodine, baseColor);

      const totRx = `[Katoda] ${catRx}  |  [Anoda] ${anoRx}`;

      return {
        initColor,
        catFinalColor,
        anoFinalColor,
        catGas,
        anoGas,
        catDeposit,
        catDepositColor,
        catDesc,
        anoDesc,
        ionRx,
        catRx,
        anoRx,
        totRx
      };
    }

    function computeCustomExperiment() {
      const title = document.getElementById("custTitle").value || "Praktikum Custom";
      const elec = document.getElementById("custElectrode").value || "C / C";
      const parts = elec.split("/");
      document.getElementById("tagCat").textContent = `Katoda (${(parts[0] || "C").trim()})`;
      document.getElementById("tagAno").textContent = `Anoda (${(parts[1] || parts[0] || "C").trim()})`;

      const eff = document.getElementById("custEffect").value;
      return {
        initColor: document.getElementById("custInitColor").value,
        catFinalColor: document.getElementById("custCatColor").value,
        anoFinalColor: document.getElementById("custAnoColor").value,
        catGas: eff === "both_gas" || eff === "cat_gas",
        anoGas: eff === "both_gas" || eff === "ano_gas" || eff === "deposit_cat",
        catDeposit: eff === "deposit_cat",
        catDepositColor: "#b45309",
        catDesc: `Reaksi reduksi berlangsung pada katoda (${title}).`,
        anoDesc: `Reaksi oksidasi berlangsung pada anoda (${title}).`,
        ionRx: `Elektrolit: ${title}`,
        catRx: document.getElementById("custCatRx").value,
        anoRx: document.getElementById("custAnoRx").value,
        totRx: document.getElementById("custTotRx").value
      };
    }

    function updateSimulationPreview() {
      isFlowing = false;
      const data = currentMode === "auto" ? computeAutoExperiment() : computeCustomExperiment();

      document.getElementById("solCat").style.backgroundColor = data.initColor;
      document.getElementById("solAno").style.backgroundColor = data.initColor;
      document.getElementById("swatchCat").style.backgroundColor = data.initColor;
      document.getElementById("swatchAno").style.backgroundColor = data.initColor;

      document.getElementById("bubblesCat").classList.remove("active");
      document.getElementById("bubblesAno").classList.remove("active");
      document.getElementById("depositCat").style.height = "0%";

      document.getElementById("obsCat").textContent = "Keadaan awal (belum dialiri arus listrik).";
      document.getElementById("obsAno").textContent = "Keadaan awal (belum dialiri arus listrik).";

      document.getElementById("rxIon").textContent = data.ionRx;
      document.getElementById("rxCat").textContent = data.catRx;
      document.getElementById("rxAno").textContent = data.anoRx;
      document.getElementById("rxTot").textContent = data.totRx;
    }

    function runElectrolysis() {
      if (isFlowing) return;
      isFlowing = true;
      const data = currentMode === "auto" ? computeAutoExperiment() : computeCustomExperiment();

      document.getElementById("solCat").style.backgroundColor = data.catFinalColor;
      document.getElementById("solAno").style.backgroundColor = data.anoFinalColor;
      document.getElementById("swatchCat").style.backgroundColor = data.catFinalColor;
      document.getElementById("swatchAno").style.backgroundColor = data.anoFinalColor;

      if (data.catGas) document.getElementById("bubblesCat").classList.add("active");
      if (data.anoGas) document.getElementById("bubblesAno").classList.add("active");
      if (data.catDeposit) {
        const dep = document.getElementById("depositCat");
        dep.style.backgroundColor = data.catDepositColor;
        dep.style.height = "60%";
      }

      document.getElementById("obsCat").textContent = data.catDesc;
      document.getElementById("obsAno").textContent = data.anoDesc;
    }

    function resetSimulation() {
      updateSimulationPreview();
    }

    updateSimulationPreview();
  </script>
</body>
</html>
