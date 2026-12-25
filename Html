<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>رفع ملفات ومجلدات — حفظ الهيكل</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    font-family: 'Cairo', system-ui, sans-serif;
    min-height: 100vh;
    background: radial-gradient(1000px 600px at 85% -10%, rgba(37,99,235,.35), transparent 60%),
                radial-gradient(800px 500px at 10% 110%, rgba(124,58,237,.30), transparent 60%),
                #0b1020;
    color: #e8ecf7;
    display: flex; justify-content: center;
    padding: 32px 16px 100px;
    -webkit-font-smoothing: antialiased;
  }
  .app { width: 100%; max-width: 860px; }
  header { text-align: center; margin-bottom: 22px; }
  .logo {
    width: 64px; height: 64px; margin: 0 auto 14px;
    border-radius: 18px;
    background: linear-gradient(135deg, #3b82f6, #8b5cf6);
    display: grid; place-items: center; font-size: 30px;
    box-shadow: 0 12px 40px rgba(59,130,246,.45);
  }
  h1 {
    font-size: clamp(22px, 5vw, 30px); font-weight: 900;
    background: linear-gradient(90deg,#93c5fd,#c4b5fd,#f0abfc);
    -webkit-background-clip: text; background-clip: text; color: transparent;
    margin-bottom: 6px;
  }
  .subtitle { color: #8b96b4; font-size: 13px; }
  .mode-badge {
    display: inline-flex; align-items: center; gap: 6px;
    margin-top: 10px; padding: 5px 14px;
    border-radius: 99px; font-size: 12px; font-weight: 700;
    background: rgba(34,197,94,.15);
    border: 1px solid rgba(34,197,94,.35);
    color: #4ade80;
  }
  .mode-badge.warn { background: rgba(245,158,11,.15); border-color: rgba(245,158,11,.35); color: #fbbf24; }
  .mode-badge.err  { background: rgba(239,68,68,.15);  border-color: rgba(239,68,68,.35);  color: #f87171; }

  .usage {
    background: rgba(255,255,255,.035);
    border: 1px solid rgba(255,255,255,.08);
    border-radius: 14px; padding: 12px 16px; margin-bottom: 18px;
  }
  .usage-head { display: flex; justify-content: space-between; align-items: center; margin-bottom: 8px; font-size: 12px; }
  .usage-head b { color: #93c5fd; }
  .usage-bar { height: 7px; border-radius: 99px; background: rgba(255,255,255,.07); overflow: hidden; }
  .usage-fill { height: 100%; width: 0%; border-radius: 99px; background: linear-gradient(90deg,#22c55e,#3b82f6,#8b5cf6); transition: width .5s ease; }

  .dropzone {
    border: 2px dashed #2a3654; border-radius: 20px;
    padding: 32px 20px; text-align: center;
    background: rgba(255,255,255,.025); cursor: pointer;
    transition: .25s;
  }
  .dropzone:hover { border-color: #3b6cf6; background: rgba(59,108,246,.06); }
  .dropzone.drag { border-color: #60a5fa; background: rgba(96,165,250,.13); }
  .dropzone.disabled { opacity: .45; pointer-events: none; }
  .dz-icon {
    width: 56px; height: 56px; margin: 0 auto 12px; border-radius: 50%;
    background: linear-gradient(135deg,rgba(59,130,246,.22),rgba(139,92,246,.22));
    border: 1px solid rgba(148,163,255,.25);
    display: grid; place-items: center; font-size: 24px;
  }
  .dz-title { font-size: 15px; font-weight: 700; margin-bottom: 4px; }
  .dz-sub { font-size: 12px; color: #7d89a8; }
  .dz-sub b { color: #60a5fa; }

  .pick-row { display: flex; gap: 10px; margin-top: 12px; flex-wrap: wrap; }
  .pick-btn {
    flex: 1; min-width: 180px;
    display: flex; align-items: center; justify-content: center; gap: 8px;
    background: linear-gradient(135deg,#3b82f6,#8b5cf6);
    color: #fff; border: none; cursor: pointer;
    font-family: inherit; font-weight: 700; font-size: 14px;
    padding: 13px 18px; border-radius: 14px;
    box-shadow: 0 8px 26px rgba(59,130,246,.42);
    transition: .22s;
  }
  .pick-btn:hover { transform: translateY(-2px); box-shadow: 0 12px 34px rgba(59,130,246,.6); }
  .pick-btn:disabled { opacity: .4; cursor: not-allowed; transform: none; box-shadow: none; }
  .pick-btn.folder { background: linear-gradient(135deg,#f59e0b,#d97706); box-shadow: 0 8px 26px rgba(245,158,11,.42); }
  .pick-btn.folder:hover { box-shadow: 0 12px 34px rgba(245,158,11,.6); }

  .section-title {
    display: flex; align-items: center; justify-content: space-between;
    margin: 22px 0 12px; font-size: 15px; font-weight: 700;
  }
  .section-title .count {
    font-size: 12px; color: #7d89a8; font-weight: 600;
    background: rgba(255,255,255,.06);
    padding: 3px 10px; border-radius: 99px;
    margin-right: 8px;
  }
  .toolbar { display: flex; gap: 8px; margin-bottom: 12px; flex-wrap: wrap; }
  .toolbar input, .toolbar select {
    background: rgba(255,255,255,.05);
    border: 1px solid rgba(255,255,255,.1);
    border-radius: 10px; padding: 8px 14px;
    color: #e8ecf7; font-family: inherit; font-size: 13px; outline: none;
  }
  .toolbar input { flex: 1; min-width: 140px; }
  .toolbar input:focus { border-color: #3b82f6; }
  .toolbar select option { background: #1a2138; }
  .refresh-btn {
    background: rgba(255,255,255,.05); border: 1px solid rgba(255,255,255,.1);
    color: #b6c0d9; border-radius: 10px; padding: 6px 14px;
    font-family: inherit; font-size: 12px; font-weight: 700; cursor: pointer; transition: .2s;
  }
  .refresh-btn:hover { background: rgba(255,255,255,.12); color: #fff; }

  .files { display: flex; flex-direction: column; gap: 10px; }
  .file-item {
    display: flex; gap: 12px; padding: 12px 14px; border-radius: 14px;
    background: rgba(255,255,255,.035);
    border: 1px solid rgba(255,255,255,.06);
    align-items: flex-start;
  }
  .file-item.uploading { border-color: rgba(59,130,246,.35); background: rgba(59,130,246,.06); }
  .file-item.done      { border-color: rgba(34,197,94,.30);  background: rgba(34,197,94,.05); }
  .file-item.error     { border-color: rgba(239,68,68,.35);  background: rgba(239,68,68,.06); }
  .file-item.selected  { border-color: #3b82f6; background: rgba(59,130,246,.1); }
  .file-icon {
    flex: 0 0 44px; height: 44px; border-radius: 11px;
    display: grid; place-items: center;
    font-size: 10px; font-weight: 800; letter-spacing: .5px; color: #fff;
    text-transform: uppercase; cursor: pointer; user-select: none;
  }
  .file-main { flex: 1; min-width: 0; }
  .file-top { display: flex; align-items: center; justify-content: space-between; gap: 10px; margin-bottom: 4px; }
  .file-name { font-size: 13px; font-weight: 600; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
  .file-meta { font-size: 11px; color: #7d89a8; flex-shrink: 0; }
  .file-path {
    font-size: 10px; color: #6b7796; margin-bottom: 6px;
    direction: ltr; text-align: left;
    white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
    font-family: ui-monospace, monospace;
  }
  .file-progress { height: 5px; border-radius: 99px; background: rgba(255,255,255,.07); overflow: hidden; margin-bottom: 6px; }
  .bar { height: 100%; width: 0%; border-radius: 99px; background: linear-gradient(90deg,#3b82f6,#8b5cf6,#ec4899); transition: width .2s ease; }
  .file-item.done  .bar { background: linear-gradient(90deg,#22c55e,#4ade80); }
  .file-item.error .bar { background: linear-gradient(90deg,#ef4444,#f87171); }
  .file-item.uploading .bar {
    width: 100% !important;
    background: linear-gradient(90deg,transparent,#3b82f6,#8b5cf6,transparent);
    background-size: 200% 100%;
    animation: loadingBar 1.4s linear infinite;
  }
  @keyframes loadingBar { 0%{background-position:200% 0} 100%{background-position:-200% 0} }
  .file-actions { display: flex; gap: 6px; flex-wrap: wrap; margin-top: 4px; }
  .mini {
    background: rgba(255,255,255,.05); border: 1px solid rgba(255,255,255,.1);
    color: #b6c0d9; border-radius: 8px; padding: 5px 10px;
    font-family: inherit; font-size: 11px; font-weight: 700;
    cursor: pointer; transition: .2s; text-decoration: none;
    display: inline-flex; align-items: center; gap: 4px; white-space: nowrap;
  }
  .mini:hover { background: rgba(255,255,255,.12); color: #fff; }
  .mini.danger:hover { background: rgba(239,68,68,.15); color: #f87171; }
  .mini.ok:hover { background: rgba(34,197,94,.15); color: #4ade80; }
  .mini.primary:hover { background: rgba(59,130,246,.2); color: #93c5fd; }
  .file-status { font-size: 11px; color: #8b96b4; font-weight: 600; }
  .file-item.done  .file-status { color: #4ade80; }
  .file-item.error .file-status { color: #f87171; }
  .empty {
    text-align: center; padding: 32px 16px; color: #6b7796; font-size: 13px;
    background: rgba(255,255,255,.02); border: 1px dashed rgba(255,255,255,.08);
    border-radius: 14px;
  }
  .actions { display: flex; gap: 12px; margin-top: 18px; justify-content: center; flex-wrap: wrap; }
  .btn {
    font-family: inherit; font-weight: 700; font-size: 15px;
    padding: 13px 30px; border-radius: 14px; border: none; cursor: pointer; transition: .2s;
  }
  .btn.ghost { background: rgba(255,255,255,.05); color: #b6c0d9; border: 1px solid rgba(255,255,255,.1); }
  .btn.ghost:hover { background: rgba(255,255,255,.12); color: #fff; }
  .btn.danger { background: rgba(239,68,68,.15); color: #f87171; border: 1px solid rgba(239,68,68,.35); }
  .btn.danger:hover { background: rgba(239,68,68,.25); color: #fff; }
  .btn.primary { min-width: 240px; display: inline-flex; align-items: center; justify-content: center; gap: 10px; }
  .btn.primary.idle { background: rgba(255,255,255,.06); color: #6b7796; border: 1px solid rgba(255,255,255,.1); }
  .btn.primary.ready { background: linear-gradient(135deg,#3b82f6,#8b5cf6); color: #fff; box-shadow: 0 8px 26px rgba(59,130,246,.42); }
  .btn.primary.uploading { background: linear-gradient(135deg,#3b82f6,#8b5cf6,#ec4899); background-size: 200% 100%; color: #fff; animation: btnFlow 1.6s linear infinite; }
  @keyframes btnFlow { 0%{background-position:0% 50%} 100%{background-position:200% 50%} }
  .btn.primary.done { background: linear-gradient(135deg,#22c55e,#4ade80); color: #fff; box-shadow: 0 8px 26px rgba(34,197,94,.42); }
  .spinner { width: 14px; height: 14px; border: 2px solid rgba(255,255,255,.35); border-top-color: #fff; border-radius: 50%; animation: spin .8s linear infinite; }
  @keyframes spin { to { transform: rotate(360deg); } }
  .toast {
    position: fixed; bottom: 26px; left: 50%; transform: translate(-50%,120%);
    background: #1a2138; border: 1px solid rgba(255,255,255,.12); color: #e8ecf7;
    padding: 12px 26px; border-radius: 14px; font-size: 14px; font-weight: 600;
    transition: transform .4s cubic-bezier(.34,1.4,.64,1); z-index: 300;
    max-width: 90vw; text-align: center;
  }
  .toast.show { transform: translate(-50%,0); }
  .log-toggle {
    position: fixed; bottom: 20px; left: 20px;
    background: rgba(255,255,255,.06); border: 1px solid rgba(255,255,255,.1);
    color: #8b96b4; border-radius: 10px; padding: 6px 12px;
    font-family: inherit; font-size: 11px; font-weight: 700;
    cursor: pointer; z-index: 150;
  }
  .log-toggle:hover { color: #fff; background: rgba(255,255,255,.12); }
  .log-panel {
    position: fixed; bottom: 60px; left: 20px;
    width: 440px; max-width: calc(100vw - 40px);
    max-height: 320px; overflow: auto;
    background: #0a0e1a; border: 1px solid rgba(255,255,255,.15);
    border-radius: 12px; padding: 12px;
    font-family: ui-monospace, monospace; font-size: 11px; line-height: 1.6;
    color: #b6c0d9; display: none; z-index: 150;
  }
  .log-panel.show { display: block; }
  .log-panel .line { margin-bottom: 3px; word-break: break-all; }
  .log-panel .err { color: #f87171; }
  .log-panel .ok { color: #4ade80; }
  .log-panel .warn { color: #fbbf24; }
  footer { text-align: center; margin-top: 44px; font-size: 12px; color: #4d5875; }
  @media (max-width: 480px) {
    .dropzone { padding: 26px 14px; }
    .btn { padding: 11px 20px; font-size: 13px; }
    .btn.primary { min-width: 100%; }
    .actions { flex-direction: column; }
    .actions .btn { width: 100%; }
    .pick-btn { min-width: 100%; }
  }
</style>
</head>
<body>

<div class="app">
  <header>
    <div class="logo">🗂️</div>
    <h1>رفع ملفات ومجلدات — حفظ الهيكل</h1>
    <p class="subtitle">Supabase Storage • روابط تحفظ بنية المجلدات</p>
    <span class="mode-badge" id="modeBadge">⏳ جارٍ التهيئة...</span>
  </header>

  <div class="usage">
    <div class="usage-head">
      <span>المساحة المستخدمة على السحابة</span>
      <span><b id="usedText">0 B</b> / 1024 MB</span>
    </div>
    <div class="usage-bar"><div class="usage-fill" id="usageFill"></div></div>
  </div>

  <div class="dropzone" id="dropzone">
    <div class="dz-icon">⬆️</div>
    <p class="dz-title">اسحب الملفات أو المجلدات هنا</p>
    <p class="dz-sub">الحد الأقصى <b>50 ميجابايت</b> لكل ملف</p>
    <input type="file" id="fileInput" multiple hidden>
    <input type="file" id="folderInput" webkitdirectory directory multiple hidden>
  </div>

  <div class="pick-row">
    <button class="pick-btn" id="pickBtn">📂 اختيار ملفات</button>
    <button class="pick-btn folder" id="folderBtn">📁 رفع مجلد كامل</button>
  </div>

  <div class="section-title">
    <span>📤 قائمة الرفع <span class="count" id="queueCount">0</span></span>
    <button class="mini" id="clearQueueBtn">🗑️ مسح</button>
  </div>
  <div class="files" id="queue"></div>

  <div class="actions">
    <button class="btn primary idle" id="uploadBtn"><span>اختر ملفات أو مجلدًا</span></button>
  </div>

  <div class="section-title">
    <span>📁 الملفات على السحابة <span class="count" id="storedCount">0</span></span>
    <button class="refresh-btn" id="refreshBtn">🔄 تحديث</button>
  </div>

  <div class="toolbar">
    <input type="text" id="searchInput" placeholder="🔍 ابحث في المسارات...">
    <select id="sortSelect">
      <option value="date-desc">📅 الأحدث</option>
      <option value="date-asc">📅 الأقدم</option>
      <option value="name-asc">🔤 الاسم ↑</option>
      <option value="name-desc">🔤 الاسم ↓</option>
      <option value="size-desc">📊 الأكبر</option>
      <option value="size-asc">📊 الأصغر</option>
    </select>
  </div>

  <div class="files" id="stored"></div>

  <div class="actions">
    <button class="btn ghost" id="selectAllBtn">✅ تحديد الكل</button>
    <button class="btn danger" id="batchDeleteBtn">🗑️ حذف المحدد</button>
  </div>

  <footer>© 2025 — Supabase Storage</footer>
</div>

<button class="log-toggle" id="logToggle">📋 السجل</button>
<div class="log-panel" id="logPanel"></div>
<div class="toast" id="toast"></div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
/* ============================================================
   ⚙️ إعدادات Supabase — استبدل القيمتين
   ============================================================ */
const SUPABASE_URL      = 'YOUR_PROJECT_URL';
const SUPABASE_ANON_KEY = 'YOUR_ANON_KEY';
const BUCKET            = 'uploads';
const MAX_SIZE          = 50 * 1024 * 1024;
const FREE_QUOTA        = 1024 * 1024 * 1024;

/* ============ سجل ============ */
const logPanel = document.getElementById('logPanel');
const logToggle = document.getElementById('logToggle');
const logLines = [];
function log(msg, type = 'info') {
  const t = new Date().toLocaleTimeString('ar-EG');
  logLines.push({ type, text: `[${t}] ${msg}` });
  if (logLines.length > 200) logLines.shift();
  renderLog();
  console.log({ info: 'ℹ️', ok: '✅', warn: '⚠️', err: '❌' }[type] || 'ℹ️', msg);
}
function renderLog() {
  logPanel.innerHTML = logLines.map(l => {
    const c = l.type === 'err' ? 'err' : l.type === 'warn' ? 'warn' : l.type === 'ok' ? 'ok' : '';
    return `<div class="line ${c}">${l.text}</div>`;
  }).join('') || '<div class="line">لا سجلات بعد</div>';
  logPanel.scrollTop = logPanel.scrollHeight;
}
logToggle.addEventListener('click', () => logPanel.classList.toggle('show'));
window.addEventListener('error', e => log('خطأ عام: ' + e.message, 'err'));
window.addEventListener('unhandledrejection', e => log('Promise مرفوض: ' + (e.reason?.message || e.reason), 'err'));

/* ============ أدوات ============ */
const $ = id => document.getElementById(id);
const uid = () => 'id-' + Date.now() + '-' + Math.random().toString(36).slice(2, 8);

function formatSize(b) {
  if (b < 1024) return b + ' B';
  if (b < 1024 ** 2) return (b / 1024).toFixed(1) + ' KB';
  if (b < 1024 ** 3) return (b / 1024 ** 2).toFixed(1) + ' MB';
  return (b / 1024 ** 3).toFixed(2) + ' GB';
}
function extOf(n) { const i = n.lastIndexOf('.'); return i > 0 ? n.slice(i + 1).toLowerCase() : 'file'; }
function colorFor(ext) {
  let h = 0; for (const c of ext) h = (h * 31 + c.charCodeAt(0)) % 360;
  return `linear-gradient(135deg, hsl(${h} 72% 56%), hsl(${(h + 40) % 360} 72% 42%))`;
}
function sanitizeFileName(name) {
  return name.replace(/[\\/:*?"<>|#%]/g, '_').replace(/\s+/g, '_').slice(0, 80);
}
function sanitizeFolderPath(folder) {
  if (!folder) return '';
  return folder.split('/')
    .map(part => part.replace(/[\\:*?"<>|#%]/g, '_').replace(/\s+/g, '_').slice(0, 60))
    .filter(p => p.length > 0)
    .join('/');
}
function stripTimestamp(name) {
  return name.replace(/^[a-z0-9]{8,15}-[a-z0-9]{2,6}-/, '').replace(/^[a-z0-9]{8,15}-/, '');
}

let toastTimer;
function toast(msg) {
  const el = $('toast'); el.textContent = msg; el.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => el.classList.remove('show'), 3500);
}
function checkConfig() {
  if (SUPABASE_URL.includes('YOUR_PROJECT') || SUPABASE_ANON_KEY.includes('YOUR_ANON')) {
    log('⚠️ ضع Project URL و anon key في الكود', 'warn');
    return false;
  }
  return true;
}

/* ============ تهيئة Supabase ============ */
let sb = null;
try {
  if (typeof supabase !== 'undefined') {
    sb = supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
  } else {
    log('❌ مكتبة Supabase لم تُحمَّل — تحقق من الاتصال', 'err');
  }
} catch (e) { log('❌ فشل تهيئة Supabase: ' + e.message, 'err'); }

/* ============ الحالة ============ */
let queue = [];
let stored = [];
let uploading = false;
let uploadTotal = 0;
let selectedIds = new Set();

/* ============ زر الرفع ============ */
function updateUploadBtn() {
  const btn = $('uploadBtn');
  const pending = queue.filter(q => q.status === 'pending' || q.status === 'error').length;
  const done = queue.filter(q => q.status === 'done').length;
  btn.classList.remove('idle', 'ready', 'uploading', 'done');
  if (uploading) {
    btn.classList.add('uploading');
    btn.innerHTML = `<span class="spinner"></span><span>جارٍ الرفع... ${done}/${uploadTotal}</span>`;
  } else if (pending > 0) {
    btn.classList.add('ready');
    btn.innerHTML = `<span>🚀 ابدأ رفع ${pending === 1 ? 'ملف واحد' : pending + ' ملفات'}</span>`;
  } else if (done > 0) {
    btn.classList.add('done');
    btn.innerHTML = `<span>✓ تم الرفع</span>`;
  } else {
    btn.classList.add('idle');
    btn.innerHTML = `<span>اختر ملفات أو مجلدًا</span>`;
  }
}

/* ============ قائمة الرفع ============ */
function addFiles(fileList) {
  if (uploading) { toast('⚠️ انتظر انتهاء الرفع'); return; }
  if (!checkConfig()) { toast('⚠️ اضبط بيانات Supabase أولًا'); return; }

  const filesArray = Array.from(fileList);
  filesArray.sort((a, b) => {
    const pa = a.webkitRelativePath || a.name;
    const pb = b.webkitRelativePath || b.name;
    return pa.localeCompare(pb, 'ar');
  });

  let added = 0, tooBig = 0, dupes = 0, empty = 0;
  for (const file of filesArray) {
    const relPath = (file.webkitRelativePath || '').replace(/^\/+/, '');
    if (file.size > MAX_SIZE) { tooBig++; continue; }
    if (file.size === 0) { empty++; continue; }
    if (queue.some(q =>
      q.file.name === file.name &&
      q.file.size === file.size &&
      (q.relPath || '') === relPath
    )) { dupes++; continue; }

    const item = {
      id: uid(), file,
      relPath,
      folder: relPath ? relPath.split('/').slice(0, -1).join('/') : '',
      status: 'pending', progress: 0, el: null
    };
    queue.push(item);
    renderQueueItem(item);
    added++;
  }

  let msg = `✅ أُضيف ${added} ملف`;
  if (tooBig) msg += ` • تجاهل ${tooBig} كبير`;
  if (dupes) msg += ` • تجاهل ${dupes} مكرر`;
  if (empty) msg += ` • تجاهل ${empty} فارغ`;
  if (added) { toast(msg); log(msg.replace('✅ ', '➕ ')); }
  else if (tooBig) toast(`⚠️ تجاهل ${tooBig} ملف — أكبر من 50 ميجا`);
  else if (dupes) toast(`⚠️ الملفات موجودة بالفعل`);
  else if (empty) toast(`⚠️ الملفات فارغة`);

  $('queueCount').textContent = queue.length;
  updateUploadBtn();
}

function renderQueueItem(item) {
  const ext = extOf(item.file.name);
  const el = document.createElement('div');
  el.className = 'file-item';
  const folderPart = item.folder || '';
  el.innerHTML = `
    <div class="file-icon" style="background:${colorFor(ext)}">${ext.slice(0,4)}</div>
    <div class="file-main">
      <div class="file-top">
        <span class="file-name"></span>
        <span class="file-meta"></span>
      </div>
      ${folderPart ? `<div class="file-path" title="${item.relPath}">📁 ${folderPart}</div>` : ''}
      <div class="file-progress"><div class="bar"></div></div>
      <div style="display:flex;justify-content:space-between;align-items:center;">
        <span class="file-status">جاهز للرفع</span>
        <button class="mini danger">✕ حذف</button>
      </div>
    </div>`;
  el.querySelector('.file-name').textContent = item.file.name;
  el.querySelector('.file-meta').textContent = formatSize(item.file.size);
  el.querySelector('.mini.danger').addEventListener('click', () => {
    if (item.status === 'uploading') return;
    queue = queue.filter(q => q.id !== item.id);
    el.style.opacity = '0';
    setTimeout(() => el.remove(), 200);
    $('queueCount').textContent = queue.length;
    updateUploadBtn();
  });
  item.el = el;
  $('queue').appendChild(el);
}

function updateQueueItem(item) {
  const el = item.el;
  el.classList.toggle('uploading', item.status === 'uploading');
  el.classList.toggle('done', item.status === 'done');
  el.classList.toggle('error', item.status === 'error');
  if (item.status === 'uploading') {
    el.querySelector('.file-status').textContent = 'جارٍ الرفع...';
  } else {
    el.querySelector('.bar').style.width = item.progress + '%';
    el.querySelector('.file-status').textContent = {
      pending: 'جاهز للرفع', done: 'تم الرفع ✓', error: 'فشل ✕'
    }[item.status] || 'جاهز';
  }
}

/* ============ ☁️ الرفع عبر SDK الرسمي ============ */
async function uploadViaSDK(file, folder, onProgress) {
  const safeName = sanitizeFileName(file.name);
  const uniqueName = Date.now().toString(36) + '-' + Math.random().toString(36).slice(2, 6) + '-' + safeName;
  const cleanFolder = sanitizeFolderPath(folder);
  const rawPath = cleanFolder ? `${cleanFolder}/${uniqueName}` : uniqueName;

  log(`📤 → ${rawPath}`);
  log(`   (${formatSize(file.size)} • ${file.type || 'غير محدد'})`);
  onProgress(40);

  try {
    const { data, error } = await sb.storage
      .from(BUCKET)
      .upload(rawPath, file, {
        cacheControl: '3600',
        upsert: false,
        contentType: file.type || 'application/octet-stream'
      });

    if (error) {
      const msg = error.message || String(error);
      if (/row-level security|policy/i.test(msg)) {
        throw new Error('RLS: السياسات لا تسمح بالرفع — شغّل سياسة INSERT للـ anon');
      }
      if (/not found|bucket.*does not exist/i.test(msg)) {
        throw new Error('الـ bucket "uploads" غير موجود — أنشئه من لوحة Supabase');
      }
      if (/exceeded|too large|max/i.test(msg)) {
        throw new Error('الملف كبير جدًا — الحد 50 ميجا في الخطة المجانية');
      }
      throw new Error(msg);
    }

    onProgress(100);
    const publicUrl = sb.storage.from(BUCKET).getPublicUrl(rawPath).data.publicUrl;
    log(`✅ نجح: ${rawPath}`, 'ok');
    return { path: rawPath, publicUrl };

  } catch (e) {
    log(`❌ فشل: ${e.message}`, 'err');
    throw e;
  }
}

/* ============ الرفع الرئيسي مع إعادة محاولة بدون مجلد ============ */
async function uploadFile(file, folder, onProgress) {
  try {
    return await uploadViaSDK(file, folder, onProgress);
  } catch (e) {
    if (folder && folder.length > 0) {
      log('⚠️ فشل مع مسار المجلد — إعادة المحاولة بدون مجلد...', 'warn');
      try {
        return await uploadViaSDK(file, '', onProgress);
      } catch (e2) {
        throw new Error(`فشل مع وبدون مجلد: ${e2.message}`);
      }
    }
    throw e;
  }
}

/* ============ 📁 قائمة الملفات (recursive) ============ */
async function listAllFiles(path = '') {
  const files = [];
  let offset = 0;
  const pageSize = 1000;

  while (true) {
    const { data, error } = await sb.storage.from(BUCKET).list(path, {
      limit: pageSize, offset,
      sortBy: { column: 'created_at', order: 'desc' }
    });
    if (error) throw error;
    if (!data || !data.length) break;

    for (const item of data) {
      if (item.id === null) {
        const folderPath = path ? `${path}/${item.name}` : item.name;
        try {
          const subFiles = await listAllFiles(folderPath);
          files.push(...subFiles);
        } catch (e) { log(`⚠️ تعذّر قراءة "${folderPath}": ${e.message}`, 'warn'); }
      } else if (item.name !== '.emptyFolderPlaceholder') {
        files.push({
          ...item,
          fullPath: path ? `${path}/${item.name}` : item.name,
          folder: path,
          displayName: stripTimestamp(item.name)
        });
      }
    }
    if (data.length < pageSize) break;
    offset += pageSize;
  }
  return files;
}

/* ============ تحميل القائمة ============ */
async function loadStored() {
  if (!checkConfig() || !sb) return;
  try {
    log('☁️ جلب الملفات من السحابة...');
    const files = await listAllFiles('');

    stored = files.map(f => ({
      id: f.fullPath,
      name: f.displayName,
      fullName: f.name,
      path: f.fullPath,
      folder: f.folder,
      size: f.metadata?.size || 0,
      type: f.metadata?.mimetype || '',
      createdAt: f.created_at,
      url: sb.storage.from(BUCKET).getPublicUrl(f.fullPath).data.publicUrl
    }));

    log(`✅ جُلب ${stored.length} ملف`, 'ok');
    selectedIds.clear();
    renderStored();
    updateUsage();
  } catch (err) {
    log('❌ فشل جلب القائمة: ' + err.message, 'err');
    $('stored').innerHTML = `<div class="empty">تعذّر التحميل: ${err.message || err}</div>`;
  }
}

function updateUsage() {
  const total = stored.reduce((s, f) => s + f.size, 0);
  $('usedText').textContent = formatSize(total);
  $('usageFill').style.width = Math.min(100, (total / FREE_QUOTA) * 100) + '%';
  $('storedCount').textContent = stored.length;
}

function getFilteredSorted() {
  const q = $('searchInput').value.trim().toLowerCase();
  const sort = $('sortSelect').value;
  let list = stored.slice();
  if (q) list = list.filter(f => f.path.toLowerCase().includes(q));
  list.sort((a, b) => {
    if (sort === 'date-desc') return new Date(b.createdAt) - new Date(a.createdAt);
    if (sort === 'date-asc')  return new Date(a.createdAt) - new Date(b.createdAt);
    if (sort === 'name-asc')  return a.name.localeCompare(b.name, 'ar');
    if (sort === 'name-desc') return b.name.localeCompare(a.name, 'ar');
    if (sort === 'size-desc') return b.size - a.size;
    if (sort === 'size-asc')  return a.size - b.size;
    return 0;
  });
  return list;
}

function renderStored() {
  const el = $('stored');
  el.innerHTML = '';
  const list = getFilteredSorted();

  if (!list.length) {
    el.innerHTML = stored.length
      ? '<div class="empty">لا توجد نتائج مطابقة</div>'
      : '<div class="empty">لا توجد ملفات على السحابة بعد</div>';
    updateBatch();
    return;
  }
  for (const f of list) el.appendChild(renderStoredFile(f));
  updateBatch();
}

function renderStoredFile(f) {
  const ext = extOf(f.name);
  const dateStr = new Date(f.createdAt).toLocaleDateString('ar-EG');
  const hasPath = f.folder && f.folder.length > 0;

  const el = document.createElement('div');
  el.className = 'file-item done';
  if (selectedIds.has(f.id)) el.classList.add('selected');

  el.innerHTML = `
    <div class="file-icon" style="background:${colorFor(ext)}" title="انقر للتحديد">${ext.slice(0,4)}</div>
    <div class="file-main">
      <div class="file-top">
        <span class="file-name"></span>
        <span class="file-meta"></span>
      </div>
      ${hasPath ? `<div class="file-path" title="${f.path}">📁 ${f.folder}</div>` : ''}
      <div class="file-actions">
        <button class="mini ok copy-btn">🔗 نسخ الرابط</button>
        <a class="mini primary download-link" target="_blank" rel="noopener" download>⬇️ تحميل</a>
        <button class="mini danger delete-btn">🗑️ حذف</button>
      </div>
    </div>`;

  el.querySelector('.file-name').textContent = f.name;
  el.querySelector('.file-name').title = f.path;
  el.querySelector('.file-meta').textContent = `${formatSize(f.size)} • ${dateStr}`;

  const dl = el.querySelector('.download-link');
  dl.href = f.url;
  dl.download = f.name;

  el.querySelector('.copy-btn').addEventListener('click', async () => {
    try { await navigator.clipboard.writeText(f.url); toast('📋 تم نسخ الرابط'); }
    catch { prompt('انسخ الرابط:', f.url); }
  });

  el.querySelector('.delete-btn').addEventListener('click', async () => {
    if (!confirm(`حذف "${f.name}" نهائيًا من السحابة؟`)) return;
    try {
      const { error } = await sb.storage.from(BUCKET).remove([f.path]);
      if (error) throw error;
      el.style.opacity = '0';
      el.style.transform = 'translateX(30px)';
      setTimeout(() => {
        el.remove();
        stored = stored.filter(x => x.id !== f.id);
        selectedIds.delete(f.id);
        updateUsage();
        updateBatch();
        if (!stored.length) renderStored();
      }, 200);
      toast('🗑️ تم الحذف');
    } catch (err) {
      log('❌ فشل الحذف: ' + err.message, 'err');
      toast('❌ ' + (err.message || 'فشل الحذف'));
    }
  });

  el.querySelector('.file-icon').addEventListener('click', () => {
    if (selectedIds.has(f.id)) { selectedIds.delete(f.id); el.classList.remove('selected'); }
    else { selectedIds.add(f.id); el.classList.add('selected'); }
    updateBatch();
  });

  return el;
}

function updateBatch() {
  const list = getFilteredSorted();
  const allSel = list.length > 0 && list.every(f => selectedIds.has(f.id));
  $('selectAllBtn').textContent = allSel ? '☑️ إلغاء التحديد' : '✅ تحديد الكل';
  $('batchDeleteBtn').textContent = selectedIds.size > 0
    ? `🗑️ حذف المحدد (${selectedIds.size})` : '🗑️ حذف المحدد';
}

/* ============ الأزرار ============ */
$('pickBtn').addEventListener('click', () => {
  if (uploading) { toast('⏳ انتظر انتهاء الرفع'); return; }
  if (!checkConfig()) { toast('⚠️ اضبط بيانات Supabase أولًا'); return; }
  $('fileInput').click();
});

$('folderBtn').addEventListener('click', () => {
  if (uploading) { toast('⏳ انتظر انتهاء الرفع'); return; }
  if (!checkConfig()) { toast('⚠️ اضبط بيانات Supabase أولًا'); return; }
  log('📁 فتح نافذة اختيار المجلد');
  $('folderInput').click();
});

$('folderInput').addEventListener('change', e => {
  const files = e.target.files;
  if (!files || !files.length) { log('⚠️ لم يُختر مجلد', 'warn'); return; }

  const firstPath = files[0].webkitRelativePath || '';
  const folderName = firstPath.split('/')[0] || 'مجلد';
  const totalSize = Array.from(files).reduce((s, f) => s + f.size, 0);

  log(`📁 المجلد: "${folderName}" — ${files.length} ملف — ${formatSize(totalSize)}`, 'ok');
  log(`   أول مسار: "${firstPath}"`);

  if (!firstPath) {
    log('⚠️ webkitRelativePath فارغ — المتصفح لا يدعم رفع المجلدات', 'warn');
  }

  addFiles(files);
  e.target.value = '';
});

$('uploadBtn').addEventListener('click', async () => {
  if (uploading) { toast('⏳ الرفع قيد التنفيذ'); return; }
  if (!checkConfig()) { toast('⚠️ اضبط بيانات Supabase أولًا'); return; }

  const pending = queue.filter(q => q.status === 'pending' || q.status === 'error');
  if (!pending.length) { $('fileInput').click(); return; }

  log(`🚀 بدء رفع ${pending.length} ملف`);
  uploading = true;
  uploadTotal = pending.length;
  $('dropzone').classList.add('disabled');
  $('pickBtn').disabled = true;
  $('folderBtn').disabled = true;
  updateUploadBtn();

  let ok = 0, fail = 0;
  for (const item of pending) {
    item.status = 'uploading';
    item.progress = 0;
    updateQueueItem(item);
    updateUploadBtn();

    try {
      await uploadFile(item.file, item.folder || '', p => {
        item.progress = p;
        updateQueueItem(item);
      });
      item.status = 'done';
      item.progress = 100;
      ok++;
    } catch (e) {
      log('❌ فشل رفع "' + item.file.name + '": ' + e.message, 'err');
      item.status = 'error';
      fail++;
    }
    updateQueueItem(item);
    updateUploadBtn();
  }

  uploading = false;
  $('dropzone').classList.remove('disabled');
  $('pickBtn').disabled = false;
  $('folderBtn').disabled = false;
  updateUploadBtn();

  if (ok > 0 && fail === 0) {
    toast(`🎉 تم رفع ${ok} ملف — المسارات محفوظة`);
    log(`🎉 ${ok}/${pending.length} نجح`, 'ok');
  } else if (ok > 0) {
    toast(`⚠️ ${ok} نجح • ${fail} فشل — افتح السجل`);
    log(`⚠️ ${ok} نجح • ${fail} فشل`, 'warn');
  } else {
    toast(`❌ فشلت جميع الملفات — افتح السجل (${fail})`);
    log(`❌ كل الملفات فشلت (${fail})`, 'err');
  }

  await loadStored();

  setTimeout(() => {
    queue = queue.filter(q => q.status !== 'done');
    [...$('queue').children].forEach(el => {
      if (el.classList.contains('done')) {
        el.style.opacity = '0';
        setTimeout(() => el.remove(), 200);
      }
    });
    $('queueCount').textContent = queue.length;
    updateUploadBtn();
  }, 1800);
});

$('clearQueueBtn').addEventListener('click', () => {
  if (uploading) { toast('⏳ انتظر انتهاء الرفع'); return; }
  if (!queue.length) { toast('القائمة فارغة'); return; }
  const c = queue.length;
  queue = [];
  $('queue').innerHTML = '';
  $('queueCount').textContent = '0';
  updateUploadBtn();
  toast(`🗑️ مُسح ${c} ملف`);
});

$('refreshBtn').addEventListener('click', () => {
  loadStored().then(() => toast('🔄 تم التحديث'));
});

$('searchInput').addEventListener('input', renderStored);
$('sortSelect').addEventListener('change', renderStored);

$('selectAllBtn').addEventListener('click', () => {
  const list = getFilteredSorted();
  if (!list.length) { toast('📁 لا توجد ملفات'); return; }
  const allSel = list.every(f => selectedIds.has(f.id));
  if (allSel) list.forEach(f => selectedIds.delete(f.id));
  else list.forEach(f => selectedIds.add(f.id));
  renderStored();
});

$('batchDeleteBtn').addEventListener('click', async () => {
  if (!selectedIds.size) { toast('☑️ حدد ملفات أولًا'); return; }
  if (!confirm(`حذف ${selectedIds.size} ملف نهائيًا؟`)) return;
  const toDelete = stored.filter(f => selectedIds.has(f.id));
  const paths = toDelete.map(f => f.path);
  try {
    const { error } = await sb.storage.from(BUCKET).remove(paths);
    if (error) throw error;
    toast(`🗑️ تم حذف ${paths.length} ملف`);
  } catch (e) {
    log('❌ فشل الحذف: ' + e.message, 'err');
    toast('❌ فشل الحذف');
  }
  selectedIds.clear();
  await loadStored();
});

/* ============ السحب والإفلات ============ */
$('dropzone').addEventListener('click', () => $('fileInput').click());
$('fileInput').addEventListener('change', e => {
  if (e.target.files?.length) addFiles(e.target.files);
  e.target.value = '';
});
['dragenter','dragover','dragleave','drop'].forEach(evt =>
  document.addEventListener(evt, e => e.preventDefault())
);
['dragenter','dragover'].forEach(evt =>
  $('dropzone').addEventListener(evt, () => $('dropzone').classList.add('drag'))
);
['dragleave','drop'].forEach(evt =>
  $('dropzone').addEventListener(evt, () => $('dropzone').classList.remove('drag'))
);
$('dropzone').addEventListener('drop', async e => {
  if (!e.dataTransfer) return;
  const items = e.dataTransfer.items;
  if (items && items.length) {
    const entries = [];
    for (const item of items) {
      if (item.kind === 'file') {
        const entry = item.webkitGetAsEntry ? item.webkitGetAsEntry() : null;
        if (entry) entries.push(entry);
      }
    }
    if (entries.some(en => en.isDirectory)) {
      log('📁 إفلات مجلد — استخراج الملفات...');
      const allFiles = [];
      for (const entry of entries) await traverseEntry(entry, allFiles);
      if (allFiles.length) { log(`📁 ${allFiles.length} ملف`); addFiles(allFiles); }
      return;
    }
  }
  if (e.dataTransfer.files?.length) addFiles(e.dataTransfer.files);
});

function traverseEntry(entry, files) {
  return new Promise(resolve => {
    if (entry.isFile) {
      entry.file(file => {
        try {
          Object.defineProperty(file, 'webkitRelativePath', {
            value: entry.fullPath.replace(/^\/+/, '')
          });
        } catch {}
        files.push(file);
        resolve();
      }, () => resolve());
    } else if (entry.isDirectory) {
      const reader = entry.createReader();
      const readAll = () => {
        reader.readEntries(async entries => {
          if (!entries.length) { resolve(); return; }
          for (const e of entries) await traverseEntry(e, files);
          readAll();
        }, () => resolve());
      };
      readAll();
    } else resolve();
  });
}

/* ============ التشغيل ============ */
(async function start() {
  const badge = $('modeBadge');

  if (!checkConfig()) {
    badge.textContent = '⚠️ ضع بيانات Supabase أولًا';
    badge.classList.add('warn');
    updateUploadBtn();
    renderStored();
    return;
  }
  if (!sb) {
    badge.textContent = '❌ فشل تحميل مكتبة Supabase';
    badge.classList.add('err');
    updateUploadBtn();
    return;
  }

  log('🔍 اختبار الاتصال بـ Supabase...');
  try {
    const { data, error } = await sb.storage.from(BUCKET).list('', { limit: 1 });
    if (error) {
      const msg = error.message || String(error);
      if (/not found|does not exist/i.test(msg)) {
        badge.textContent = '❌ الـ bucket "uploads" غير موجود';
        badge.classList.add('err');
        log('❌ الـ bucket "uploads" غير موجود!', 'err');
        log('→ الحل: Storage → New bucket → الاسم: uploads → Public ✓', 'warn');
        updateUploadBtn();
        return;
      }
      if (/row-level security|policy/i.test(msg)) {
        log('⚠️ مشكلة RLS — لكن الـ bucket موجود', 'warn');
        log('→ تأكد من تشغيل سياسات INSERT/SELECT/DELETE للـ anon', 'warn');
      } else {
        log('⚠️ تحذير: ' + msg, 'warn');
      }
    } else {
      log(`✅ الاتصال ناجح — ${data.length} ملف في الـ bucket`, 'ok');
    }
  } catch (e) {
    log('❌ خطأ الاتصال: ' + e.message, 'err');
  }

  badge.textContent = '☁️ متصل بـ Supabase — جاهز للرفع';
  log('✨ الصفحة جاهزة', 'ok');
  updateUploadBtn();
  await loadStored();
})();
</script>

</body>
</html>
