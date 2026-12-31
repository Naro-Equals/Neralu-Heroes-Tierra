$p = "$env:USERPROFILE\Proyectos\Neralu-Heroes-Tierra"; New-Item -ItemType Directory -Force -Path "$p\.github\workflows" | Out-Null; @'
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mundo Neralu · Héroes de Tierra</title>
  <style>
    :root {
      --bg:#090a0f; --panel:#11151f; --panel-2:#161b28; --text:#eef2f7; --muted:#9aa5b8;
      --accent:#00e5ff; --accent-soft:rgba(0,229,255,.14); --line:#262d3f; --ok:#22c55e;
    }
    * { box-sizing:border-box; }
    body { margin:0; background:var(--bg); color:var(--text); font-family:Georgia,"Times New Roman",serif; padding:24px; }
    .wrap { max-width:1040px; margin:0 auto; }
    header { display:flex; justify-content:space-between; gap:16px; flex-wrap:wrap; align-items:flex-end; border-bottom:1px solid var(--line); padding-bottom:16px; margin-bottom:18px; }
    h1 { margin:0; font-size:30px; font-weight:600; }
    .sub { font-family:system-ui,sans-serif; font-size:13px; color:var(--muted); margin-top:4px; }
    .stats { display:flex; gap:10px; flex-wrap:wrap; font-family:system-ui,sans-serif; font-size:12px; }
    .pill { padding:6px 10px; border-radius:999px; border:1px solid var(--line); background:var(--panel); color:var(--muted); }
    .toolbar { display:grid; grid-template-columns:1fr auto auto auto auto; gap:10px; margin-bottom:18px; font-family:system-ui,sans-serif; }
    input, select, textarea, button { font-family:system-ui,sans-serif; border-radius:10px; border:1px solid var(--line); background:var(--panel); color:var(--text); padding:10px 12px; font-size:14px; }
    input:focus, select:focus, textarea:focus { outline:none; border-color:var(--accent); }
    button { cursor:pointer; transition:border-color .15s, background .15s; }
    button:hover { border-color:var(--accent); }
    button.primary { background:var(--accent-soft); border-color:rgba(0,229,255,.45); color:var(--accent); font-weight:600; }
    .grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(290px,1fr)); gap:16px; }
    article { display:flex; flex-direction:column; gap:10px; background:var(--panel); border:1px solid var(--line); border-radius:14px; padding:18px; }
    .top { display:flex; justify-content:space-between; gap:8px; align-items:center; }
    .role { font-family:system-ui,sans-serif; font-size:11px; color:var(--accent); text-transform:uppercase; letter-spacing:.08em; }
    .zona { font-family:system-ui,sans-serif; font-size:11px; color:var(--muted); background:var(--panel-2); padding:3px 8px; border-radius:999px; border:1px solid var(--line); }
    h2 { margin:0; font-size:21px; }
    p { margin:0; color:var(--muted); line-height:1.55; font-size:15px; }
    .nota { font-family:system-ui,sans-serif; font-size:13px; color:var(--text); border-left:2px solid var(--accent); padding:4px 0 4px 10px; }
    .actions { display:flex; gap:8px; margin-top:auto; padding-top:8px; flex-wrap:wrap; }
    .actions button { padding:6px 10px; font-size:12px; }
    dialog { width:min(560px,94vw); border:1px solid var(--line); border-radius:16px; background:var(--panel); color:var(--text); padding:22px; }
    dialog::backdrop { background:rgba(0,0,0,.72); }
    .form-grid { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin-top:12px; }
    .full { grid-column:1 / -1; }
    .dialog-foot { display:flex; justify-content:flex-end; gap:8px; margin-top:14px; }
    .empty { padding:36px; text-align:center; border:1px dashed var(--line); border-radius:14px; color:var(--muted); font-family:system-ui,sans-serif; }
    @media (max-width:760px) { .toolbar { grid-template-columns:1fr 1fr; } .form-grid { grid-template-columns:1fr; } }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div>
        <h1>Héroes de Tierra</h1>
        <div class="sub">Registro civil y de campo · Mundo Neralu (sin conexión + localStorage)</div>
      </div>
      <div class="stats" id="stats"></div>
    </header>
    <div class="toolbar">
      <input id="q" type="search" placeholder="Buscar por nombre, oficio, zona o regla..." />
      <select id="filtroOficio"><option value="">Todos los oficios</option></select>
      <button id="btnNuevo" class="primary" type="button">+ Nueva ficha</button>
      <button id="btnExport" type="button">Exportar JSON</button>
      <button id="btnReset" type="button">Restaurar base</button>
    </div>
    <section class="grid" id="grid"></section>
  </div>

  <dialog id="dlgFicha">
    <form method="dialog" id="formFicha">
      <h2 id="dlgTitulo">Nueva ficha de campo</h2>
      <div class="form-grid">
        <input id="fNombre" required placeholder="Nombre completo" />
        <input id="fOficio" required placeholder="Oficio (ej. Mecánico de barrio)" />
        <input id="fZona" placeholder="Zona o corredor (ej. Oriente CDMX)" />
        <input id="fTurno" placeholder="Turno / disponibilidad" />
        <textarea id="fBio" class="full" rows="3" required placeholder="Qué resuelve en la calle o en su oficio..."></textarea>
        <input id="fNota" class="full" required placeholder="Regla práctica o nota corta" />
      </div>
      <div class="dialog-foot">
        <button type="button" id="btnCancelar">Cancelar</button>
        <button type="submit" class="primary">Guardar</button>
      </div>
    </form>
  </dialog>

  <script>
    const STORAGE_KEY = "neralu_heroes_tierra_v1";
    const BASE = [
      { id:"h1", nombre:"Don Aurelio", oficio:"Mecánico de barrio", zona:"Iztacalco", turno:"Diurno", bio:"Endereza chasis y salva motores viejos sin refacciones caras.", nota:"Regla: si truena parejo, no lo abras por gusto." },
      { id:"h2", nombre:"Carmen Ortiz", oficio:"Enfermera de turno", zona:"Hospital de zona", turno:"Nocturno", bio:"Sostiene guardias nocturnas cuando el hospital se queda corto.", nota:"Lleva siempre gasa extra y agua fría." },
      { id:"h3", nombre:"Ramiro Solís", oficio:"Operador de ruta", zona:"Corredor Oriente", turno:"Madrugada", bio:"Conoce cada bache del oriente y avisa antes de que cierre el paso.", nota:"Sale diez minutos antes cuando hay llovizna." },
      { id:"h4", nombre:"Elena Paredes", oficio:"Panadera de horno", zona:"Granjas", turno:"04:00 - 13:00", bio:"Mantiene masa madre viva y reparte pan caliente a vecinos de guardia.", nota:"La levadura no perdona prisas ni corrientes." },
      { id:"h5", nombre:"Tomás Beltrán", oficio:"Electricista de oficio", zona:"Centro / Viaducto", turno:"Guardia", bio:"Diagnostica tableros viejos y cortes por lluvia sin improvisar empalmes.", nota:"Baja el térmico principal antes de medir." }
    ];
    let items = cargar();
    const grid = document.getElementById("grid"), stats = document.getElementById("stats");
    const q = document.getElementById("q"), filtro = document.getElementById("filtroOficio");
    const dlg = document.getElementById("dlgFicha"), form = document.getElementById("formFicha");

    function cargar() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        const parsed = raw ? JSON.parse(raw) : null;
        return Array.isArray(parsed) && parsed.length ? parsed : structuredClone(BASE);
      } catch { return structuredClone(BASE); }
    }
    function guardar() { localStorage.setItem(STORAGE_KEY, JSON.stringify(items)); }
    function esc(s) { return String(s ?? "").replace(/[&<>"']/g, c => ({ "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;" }[c])); }

    function syncFiltros() {
      const actual = filtro.value;
      const oficios = [...new Set(items.map(i => i.oficio).filter(Boolean))].sort();
      filtro.innerHTML = `<option value="">Todos los oficios</option>` + oficios.map(o => `<option value="${esc(o)}">${esc(o)}</option>`).join("");
      filtro.value = oficios.includes(actual) ? actual : "";
    }

    function render() {
      syncFiltros();
      const term = q.value.trim().toLowerCase();
      const ofi = filtro.value;
      const filtrados = items.filter(i => {
        const okOfi = !ofi || i.oficio === ofi;
        const
