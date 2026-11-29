<!DOCTYPE html>  
<html lang="ar" dir="rtl">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>منظومة صقر | الرصد الذكي للأجواء</title>  
<script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@4.20.0"></script>  
<script src="https://cdn.jsdelivr.net/npm/@tensorflow-models/coco-ssd@2.2.3"></script>  
<style>  
  * { box-sizing: border-box; }  
  body {  
    font-family: -apple-system, BlinkMacSystemFont, sans-serif;  
    background: radial-gradient(circle at top, #0f172a, #020617);  
    color: #f8fafc;  
    margin: 0;  
    padding: 14px;  
    text-align: center;  
  }  
  .container { max-width: 720px; margin: auto; }  
  .header {  
    background: linear-gradient(135deg, #0f172a, #1e293b);  
    border: 1px solid #334155;  
    border-radius: 16px;  
    padding: 12px 16px;  
    margin-bottom: 12px;  
    user-select: none;  
  }  
  .header h1 {  
    margin: 0;  
    font-size: 1.45rem;  
    color: #38bdf8;  
    cursor: pointer;  
  }  
  .header p {  
    margin: 4px 0 0;  
    font-size: 0.85rem;  
    color: #94a3b8;  
  }  
  .top-meta {  
    display: flex;  
    justify-content: space-between;  
    align-items: center;  
    background: #0f172a;  
    border: 1px solid #1e293b;  
    border-radius: 12px;  
    padding: 8px 14px;  
    margin-bottom: 10px;  
    font-size: 0.85rem;  
    color: #cbd5e1;  
  }  
  .badge {  
    padding: 3px 10px;  
    border-radius: 999px;  
    font-weight: bold;  
    font-size: 0.8rem;  
    background: #1e293b;  
    color: #38bdf8;  
  }  
  .badge.warn-badge { background: #b45309; color: #fef3c7; }  
  .badge.crit-badge { background: #dc2626; color: #fee2e2; }  
  .badge.bird-badge { background: #15803d; color: #dcfce7; }  
  .badge.tg-badge { background: #0284c7; color: #e0f2fe; }  
  .video-wrap {  
    position: relative;  
    border-radius: 16px;  
    overflow: hidden;  
    border: 3px solid #334155;  
    background: #000;  
    transition: border-color 0.2s, box-shadow 0.2s;  
  }  
  .video-wrap.danger {  
    border-color: #ef4444;  
    box-shadow: 0 0 22px rgba(239, 68, 68, 0.55);  
  }  
  .video-wrap.warning {  
    border-color: #f59e0b;  
    box-shadow: 0 0 16px rgba(245, 158, 11, 0.35);  
  }  
  .video-wrap.safe-bird {  
    border-color: #22c55e;  
  }  
  video, canvas { width: 100%; display: block; }  
  .mirrored { transform: scaleX(-1); }  
  canvas { position: absolute; top: 0; left: 0; }  
  .status {  
    margin: 12px 0;  
    padding: 13px;  
    border-radius: 12px;  
    font-size: 1.08rem;  
    font-weight: bold;  
    background: #1e293b;  
    border: 1px solid #334155;  
  }  
  .status.alert {  
    background: #dc2626;  
    border-color: #fca5a5;  
    animation: pulse 0.65s infinite;  
  }  
  .status.warning {  
    background: #b45309;  
    border-color: #fcd34d;  
  }  
  .status.bird {  
    background: #15803d;  
    border-color: #86efac;  
  }  
  @keyframes pulse {  
    0%, 100% { opacity: 1; }  
    50% { opacity: 0.68; }  
  }  
  .controls {  
    display: flex;  
    gap: 8px;  
    justify-content: center;  
    flex-wrap: wrap;  
    margin-bottom: 12px;  
  }  
  button {  
    padding: 11px 14px;  
    border: none;  
    border-radius: 10px;  
    font-size: 0.9rem;  
    font-weight: bold;  
    cursor: pointer;  
    background: #2563eb;  
    color: #fff;  
  }  
  button.sec { background: #334155; }  
  button.warn { background: #b45309; }  
  button.export { background: #0f766e; }  
  button.tg-btn { background: #0284c7; }  
  .panel {  
    background: #0f172a;  
    border: 1px solid #1e293b;  
    border-radius: 14px;  
    padding: 12px 14px;  
    margin-bottom: 10px;  
    text-align: right;  
  }  
  .hidden-panel { display: none; }  
  .slider-row {  
    display: flex;  
    align-items: center;  
    justify-content: space-between;  
    gap: 10px;  
    font-size: 0.9rem;  
  }  
  input[type="range"] { flex: 1; accent-color: #38bdf8; }  
  .tg-grid {  
    display: grid;  
    grid-template-columns: 1fr 1fr;  
    gap: 8px;  
    margin-top: 8px;  
  }  
  @media (max-width: 520px) {  
    .tg-grid { grid-template-columns: 1fr; }  
  }  
  .tg-input {  
    width: 100%;  
    padding: 9px 11px;  
    border-radius: 9px;  
    border: 1px solid #334155;  
    background: #020617;  
    color: #f8fafc;  
    font-size: 0.85rem;  
    direction: ltr;  
    text-align: left;  
  }  
  .tg-status {  
    margin-top: 8px;  
    font-size: 0.82rem;  
    color: #94a3b8;  
  }  
  .stats {  
    display: grid;  
    grid-template-columns: 1fr 1fr;  
    gap: 10px;  
    margin-bottom: 10px;  
  }  
  .stat-card {  
    background: #1e293b;  
    border-radius: 12px;  
    padding: 10px;  
    text-align: center;  
  }  
  .stat-card span { display: block; font-size: 0.8rem; color: #94a3b8; }  
  .stat-card strong { font-size: 1.35rem; color: #f8fafc; }  
  .section-head {  
    display: flex;  
    justify-content: space-between;  
    align-items: center;  
    gap: 8px;  
    flex-wrap: wrap;  
    margin-bottom: 8px;  
    font-size: 0.92rem;  
    color: #e2e8f0;  
  }  
  .btn-group { display: flex; gap: 6px; flex-wrap: wrap; }  
  .btn-group button { padding: 6px 10px; font-size: 0.78rem; }  
  ul#logList {  
    list-style: none;  
    padding: 0;  
    margin: 0;  
    font-size: 0.85rem;  
    color: #cbd5e1;  
  }  
  ul#logList li {  
    display: flex;  
    align-items: center;  
    justify-content: space-between;  
    gap: 10px;  
    padding: 7px 0;  
    border-bottom: 1px solid #1e293b;  
  }  
  ul#logList li:last-child { border-bottom: none; }  
  .log-text { flex: 1; }  
  .snap-thumb {  
    width: 64px;  
    height: 44px;  
    object-fit: cover;  
    border-radius: 6px;  
    border: 1px solid #475569;  
  }  
</style>  
</head>  
<body>  
<div class="container">  
  <div class="header">  
    <h1 id="brandTitle" onclick="handleTitleTap()">🦅 منظومة صقر</h1>  
    <p>نظام الرصد الذكي للدرون والتمييز عن الطيور</p>  
  </div>  
  
  <div class="top-meta">  
    <span>مدة الجلسة: <strong id="sessionTimer">00:00</strong></span>  
    <span>مستوى التهديد: <span id="threatBadge" class="badge">آمن</span></span>  
  </div>  
  
  <div id="videoWrap" class="video-wrap">  
    <video id="video" autoplay playsinline muted></video>  
    <canvas id="canvas"></canvas>  
  </div>  
  
  <div id="status" class="status">اضغط "تشغيل المنظومة" لبدء الرصد</div>  
  
  <div class="controls">  
    <button onclick="startSystem()">تشغيل المنظومة</button>  
    <button class="sec" onclick="toggleSound()">الصوت: <span id="soundState">مفعّل</span></button>  
    <button class="warn" onclick="testAlarm()">اختبار الصوت</button>  
    <button class="sec" onclick="switchCamera()">تبديل الكاميرا</button>  
  </div>  
  
  <div class="panel">  
    <div class="slider-row">  
      <label for="thresholdSlider">حساسية الرصد: <strong id="thresholdVal">45%</strong></label>  
      <input id="thresholdSlider" type="range" min="25" max="85" value="45" oninput="updateThreshold(this.value)">  
    </div>  
  </div>  
  
  <div id="tgPanel" class="panel hidden-panel">  
    <div class="section-head">  
      <div>  
        <strong>📲 إشعارات تيليجرام الفورية (وضع المالك)</strong>  
        <span id="tgBadge" class="badge tg-badge">جاهز للربط</span>  
      </div>  
      <div class="btn-group">  
        <button class="tg-btn" onclick="sendTelegramTest()">إرسال رسالة تجريبية</button>  
        <button class="sec" onclick="toggleTelegramAuto()">الإرسال التلقائي: <span id="tgAutoState">مفعّل</span></button>  
        <button class="sec" onclick="hideTgPanel()">إخفاء</button>  
      </div>  
    </div>  
    <div class="tg-grid">  
      <input id="tgToken" class="tg-input" type="password" placeholder="Bot Token (من BotFather)" oninput="saveTgConfig()">  
      <input id="tgChatId" class="tg-input" type="text" placeholder="Chat ID (رقم محادثتك)" oninput="saveTgConfig()">  
    </div>  
    <div id="tgStatus" class="tg-status">لوحة إعدادات تيليجرام ظاهرة لك فقط (اضغط على العنوان 5 مرات لإظهارها أو إخفائها).</div>  
  </div>  
  
  <div class="stats">  
    <div class="stat-card">  
      <span>⚠️ إنذارات الأجسام الطائرة</span>  
      <strong id="alertCount">0</strong>  
    </div>  
    <div class="stat-card">  
      <span>🕊️ طيور تم تمييزها</span>  
      <strong id="birdCount">0</strong>  
    </div>  
  </div>  
  
  <div class="panel">  
    <div class="section-head">  
      <strong>سجل الرصد واللقطات</strong>  
      <div class="btn-group">  
        <button class="export" onclick="exportCSV()">تصدير CSV</button>  
        <button class="sec" onclick="clearLogs()">مسح السجل</button>  
      </div>  
    </div>  
    <ul id="logList">  
      <li><span class="log-text">بانتظار بدء الرصد...</span></li>  
    </ul>  
  </div>  
</div>  
  
<script>  
  // يمكنك وضع قيمة افتراضية ثابتة هنا لاستخدامك الخاص، مع الحذر من نشرها في مستودع عام  
  const DEFAULT_TG_TOKEN = "";  
  const DEFAULT_TG_CHAT_ID = "";  
  
  let model, audioCtx, soundOn = true, facing = "environment", stream;  
  let minScore = 0.45;  
  let lastBeepTime = 0;  
  let lastSnapTime = 0;  
  let lastTgSendTime = 0;  
  let lastLogState = "";  
  let alertTotal = 0;  
  let birdTotal = 0;  
  let sessionSeconds = 0;  
  let timerStarted = false;  
  let tgAutoEnabled = true;  
  let titleTapCount = 0;  
  let eventRecords = [];  
  
  const video = document.getElementById("video");  
  const canvas = document.getElementById("canvas");  
  const ctx = canvas.getContext("2d");  
  const statusEl = document.getElementById("status");  
  const videoWrap = document.getElementById("videoWrap");  
  const threatBadge = document.getElementById("threatBadge");  
  const logList = document.getElementById("logList");  
  const timerEl = document.getElementById("sessionTimer");  
  const tgPanel = document.getElementById("tgPanel");  
  const tgTokenInput = document.getElementById("tgToken");  
  const tgChatIdInput = document.getElementById("tgChatId");  
  const tgStatusEl = document.getElementById("tgStatus");  
  const tgBadge = document.getElementById("tgBadge");  
  
  function setTgPanelVisible(visible) {  
    tgPanel.classList.toggle("hidden-panel", !visible);  
  }  
  
  function hideTgPanel() {  
    setTgPanelVisible(false);  
  }  
  
  function handleTitleTap() {  
    titleTapCount++;  
    if (titleTapCount >= 5) {  
      titleTapCount = 0;  
      const isHidden = tgPanel.classList.contains("hidden-panel");  
      setTgPanelVisible(isHidden);  
    }  
  }  
  
  // إظهار اللوحة تلقائياً إذا كان الرابط يحتوي على ?owner=1  
  try {  
    const params = new URLSearchParams(window.location.search);  
    if (params.get("owner") === "1") {  
      setTgPanelVisible(true);  
    }  
  } catch (e) {}  
  
  // استرجاع القيم المحفوظة أو الافتراضية  
  try {  
    const savedToken = localStorage.getItem("saqr_tg_token");  
    const savedChatId = localStorage.getItem("saqr_tg_chatid");  
    tgTokenInput.value = savedToken !== null ? savedToken : DEFAULT_TG_TOKEN;  
    tgChatIdInput.value = savedChatId !== null ? savedChatId : DEFAULT_TG_CHAT_ID;  
    if (tgTokenInput.value && tgChatIdInput.value) {  
      tgBadge.textContent = "مربوط";  
    }  
  } catch (e) {}  
  
  function saveTgConfig() {  
    try {  
      localStorage.setItem("saqr_tg_token", tgTokenInput.value.trim());  
      localStorage.setItem("saqr_tg_chatid", tgChatIdInput.value.trim());  
    } catch (e) {}  
    tgBadge.textContent = (tgTokenInput.value.trim() && tgChatIdInput.value.trim()) ? "مربوط" : "غير مكتمل";  
  }  
  
  function toggleTelegramAuto() {  
    tgAutoEnabled = !tgAutoEnabled;  
    document.getElementById("tgAutoState").textContent = tgAutoEnabled ? "مفعّل" : "متوقف";  
  }  
  
  async function sendTelegramAlert(captionText, includePhoto = true) {  
    const token = tgTokenInput.value.trim() || DEFAULT_TG_TOKEN.trim();  
    const chatId = tgChatIdInput.value.trim() || DEFAULT_TG_CHAT_ID.trim();  
    if (!token || !chatId) {  
      tgStatusEl.textContent = "⚠️ بيانات تيليجرام غير مضبوطة. اضغط على العنوان 5 مرات لإظهار الإعدادات.";  
      return;  
    }  
  
    try {  
      if (includePhoto && video.videoWidth > 0) {  
        const snapCanvas = document.createElement("canvas");  
        snapCanvas.width = 480;  
        snapCanvas.height = Math.round((video.videoHeight / video.videoWidth) * 480) || 320;  
        const sctx = snapCanvas.getContext("2d");  
        sctx.drawImage(video, 0, 0, snapCanvas.width, snapCanvas.height);  
        sctx.drawImage(canvas, 0, 0, snapCanvas.width, snapCanvas.height);  
  
        const blob = await new Promise(resolve => snapCanvas.toBlob(resolve, "image/jpeg", 0.82));  
        const formData = new FormData();  
        formData.append("chat_id", chatId);  
        formData.append("photo", blob, "saqr-alert.jpg");  
        formData.append("caption", captionText);  
  
        const res = await fetch(`https://api.telegram.org/bot${token}/sendPhoto`, {  
          method: "POST",  
          body: formData  
        });  
        const data = await res.json();  
        if (data.ok) {  
          tgStatusEl.textContent = `✅ تم إرسال الإنذار بالصورة إلى تيليجرام (${new Date().toLocaleTimeString("ar-SA")})`;  
          tgBadge.textContent = "متصل ويعمل";  
        } else {  
          tgStatusEl.textContent = `❌ تعذّر الإرسال: ${data.description || "تأكد من التوكن ورقم المحادثة"}`;  
        }  
      } else {  
        const res = await fetch(`https://api.telegram.org/bot${token}/sendMessage`, {  
          method: "POST",  
          headers: { "Content-Type": "application/json" },  
          body: JSON.stringify({ chat_id: chatId, text: captionText })  
        });  
        const data = await res.json();  
        if (data.ok) {  
          tgStatusEl.textContent = `✅ تم إرسال الرسالة التجريبية بنجاح!`;  
          tgBadge.textContent = "متصل ويعمل";  
        } else {  
          tgStatusEl.textContent = `❌ تعذّر الإرسال: ${data.description || "تأكد من البيانات"}`;  
        }  
      }  
    } catch (err) {  
      tgStatusEl.textContent = "❌ خطأ في الاتصال بالإنترنت أو تيليجرام.";  
    }  
  }  
  
  function sendTelegramTest() {  
    const time = new Date().toLocaleTimeString("ar-SA");  
    sendTelegramAlert(`🦅 منظومة صقر:\nتم ربط البوت بنجاح! النظام جاهز لإرسال تنبيهات الرصد الفورية.\nالوقت: ${time}`, false);  
  }  
  
  function startTimer() {  
    if (timerStarted) return;  
    timerStarted = true;  
    setInterval(() => {  
      sessionSeconds++;  
      const m = String(Math.floor(sessionSeconds / 60)).padStart(2, "0");  
      const s = String(sessionSeconds % 60).padStart(2, "0");  
      timerEl.textContent = `${m}:${s}`;  
    }, 1000);  
  }  
  
  function updateThreshold(val) {  
    minScore = val / 100;  
    document.getElementById("thresholdVal").textContent = val + "%";  
  }  
  
  function setThreatLevel(level, text, cls) {  
    threatBadge.textContent = text;  
    threatBadge.className = "badge " + cls;  
  }  
  
  function playAlertTone() {  
    if (!soundOn) return;  
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();  
    if (audioCtx.state === "suspended") audioCtx.resume();  
  
    const now = audioCtx.currentTime;  
    [980, 1280].forEach((freq, idx) => {  
      const osc = audioCtx.createOscillator();  
      const gain = audioCtx.createGain();  
      osc.type = "sawtooth";  
      osc.frequency.setValueAtTime(freq, now + idx * 0.14);  
      gain.gain.setValueAtTime(0.28, now + idx * 0.14);  
      gain.gain.exponentialRampToValueAtTime(0.01, now + idx * 0.14 + 0.13);  
      osc.connect(gain);  
      gain.connect(audioCtx.destination);  
      osc.start(now + idx * 0.14);  
      osc.stop(now + idx * 0.14 + 0.14);  
    });  
  }  
  
  function testAlarm() {  
    playAlertTone();  
  }  
  
  function toggleSound() {  
    soundOn = !soundOn;  
    document.getElementById("soundState").textContent = soundOn ? "مفعّل" : "مكتوم";  
  }  
  
  function captureSnapshot() {  
    const snapCanvas = document.createElement("canvas");  
    snapCanvas.width = 160;  
    snapCanvas.height = 110;  
    const sctx = snapCanvas.getContext("2d");  
    sctx.drawImage(video, 0, 0, snapCanvas.width, snapCanvas.height);  
    sctx.drawImage(canvas, 0, 0, snapCanvas.width, snapCanvas.height);  
    return snapCanvas.toDataURL("image/jpeg", 0.72);  
  }  
  
  function addLog(text, withSnapshot = false, level = "آمن", pct = 0) {  
    const now = new Date();  
    const time = now.toLocaleTimeString("ar-SA", { hour: "2-digit", minute: "2-digit", second: "2-digit" });  
    const imgSrc = withSnapshot ? captureSnapshot() : "";  
  
    eventRecords.unshift({  
      time,  
      level,  
      confidence: pct ? pct + "%" : "-",  
      details: text  
    });  
  
    if (logList.children.length === 1 && logList.children[0].textContent.includes("بانتظار")) {  
      logList.innerHTML = "";  
    }  
  
    const li = document.createElement("li");  
    const span = document.createElement("span");  
    span.className = "log-text";  
    span.textContent = `[${time}] ${text}`;  
    li.appendChild(span);  
  
    if (imgSrc) {  
      const img = document.createElement("img");  
      img.src = imgSrc;  
      img.className = "snap-thumb";  
      img.alt = "لقطة رصد";  
      li.appendChild(img);  
    }  
  
    logList.prepend(li);  
    while (logList.children.length > 5) {  
      logList.removeChild(logList.lastChild);  
    }  
  }  
  
  function exportCSV() {  
    if (!eventRecords.length) return;  
    const rows = [  
      ["الوقت", "مستوى التهديد", "نسبة الثقة", "التفاصيل"],  
      ...eventRecords.map(r => [r.time, r.level, r.confidence, r.details])  
    ];  
    const csvContent = "\uFEFF" + rows.map(e => e.map(v => `"${String(v).replace(/"/g, '""')}"`).join(",")).join("\n");  
    const blob = new Blob([csvContent], { type: "text/csv;charset=utf-8;" });  
    const url = URL.createObjectURL(blob);  
    const a = document.createElement("a");  
    a.href = url;  
    a.download = "saqr-radar-log.csv";  
    a.click();  
    URL.revokeObjectURL(url);  
  }  
  
  function clearLogs() {  
    alertTotal = 0;  
    birdTotal = 0;  
    eventRecords = [];  
    document.getElementById("alertCount").textContent = "0";  
    document.getElementById("birdCount").textContent = "0";  
    logList.innerHTML = '<li><span class="log-text">تم تصفير السجل والعدادات.</span></li>';  
    lastLogState = "";  
  }  
  
  function applyMirrorStyle() {  
    const isFront = facing === "user";  
    video.classList.toggle("mirrored", isFront);  
    canvas.classList.toggle("mirrored", isFront);  
  }  
  
  async function switchCamera() {  
    facing = facing === "environment" ? "user" : "environment";  
    if (stream) stream.getTracks().forEach(t => t.stop());  
    await initCamera();  
  }  
  
  async function initCamera() {  
    applyMirrorStyle();  
    stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: facing }, audio: false });  
    video.srcObject = stream;  
    await new Promise(r => video.onloadedmetadata = r);  
    canvas.width = video.videoWidth;  
    canvas.height = video.videoHeight;  
  }  
  
  async function startSystem() {  
    statusEl.textContent = "جاري تهيئة منظومة صقر وتحميل النموذج...";  
    if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();  
    if (audioCtx.state === "suspended") await audioCtx.resume();  
    await initCamera();  
    if (!model) model = await cocoSsd.load();  
    startTimer();  
    statusEl.textContent = "منظومة صقر نشطة - المجال تحت المراقبة";  
    addLog("تم تشغيل المنظومة بنجاح.", false, "آمن", 0);  
    detectLoop();  
  }  
  
  async function detectLoop() {  
    const predictions = await model.detect(video);  
    ctx.clearRect(0, 0, canvas.width, canvas.height);  
  
    let foundBird = false;  
    let foundAlertObj = false;  
    let maxAlertPct = 0;  
    let maxBirdPct = 0;  
  
    predictions.forEach(p => {  
      if (p.score < minScore) return;  
      const [x, y, w, h] = p.bbox;  
      const label = p.class;  
      const pct = Math.round(p.score * 100);  
  
      const isBird = label === "bird";  
      const isFlyingOrTech = ["airplane", "kite", "frisbee", "remote"].includes(label);  
  
      if (isBird) {  
        foundBird = true;  
        if (pct > maxBirdPct) maxBirdPct = pct;  
      }  
      if (isFlyingOrTech) {  
        foundAlertObj = true;  
        if (pct > maxAlertPct) maxAlertPct = pct;  
      }  
  
      ctx.strokeStyle = isFlyingOrTech ? "#ef4444" : (isBird ? "#22c55e" : "#38bdf8");  
      ctx.lineWidth = 3;  
      ctx.strokeRect(x, y, w, h);  
      ctx.fillStyle = ctx.strokeStyle;  
      ctx.font = "bold 17px sans-serif";  
      const arName = isBird ? "طائر / حمامة" : (isFlyingOrTech ? "هدف طائر / درون" : label);  
      ctx.fillText(`${arName} (${pct}%)`, x, y > 24 ? y - 6 : y + 20);  
    });  
  
    const now = Date.now();  
    if (foundAlertObj) {  
      const isCritical = maxAlertPct >= 65;  
      if (isCritical) {  
        setThreatLevel("critical", "إنذار مرتفع", "crit-badge");  
        statusEl.textContent = `🚨 إنذار مرتفع: هدف طائر / درون (${maxAlertPct}%)`;  
        statusEl.className = "status alert";  
        videoWrap.className = "video-wrap danger";  
      } else {  
        setThreatLevel("warning", "تحذير", "warn-badge");  
        statusEl.textContent = `⚠️ تحذير: جسم طائر محتمل (${maxAlertPct}%)`;  
        statusEl.className = "status warning";  
        videoWrap.className = "video-wrap warning";  
      }  
  
      if (now - lastBeepTime > 1200) {  
        playAlertTone();  
        lastBeepTime = now;  
      }  
  
      if (tgAutoEnabled && isCritical && (now - lastTgSendTime > 8000)) {  
        lastTgSendTime = now;  
        const time = new Date().toLocaleTimeString("ar-SA");  
        sendTelegramAlert(`🚨 إنذار مرتفع — منظومة صقر\nتم رصد هدف طائر / درون محتمل بنسبة ثقة: ${maxAlertPct}%\nالوقت: ${time}`, true);  
      }  
  
      if (lastLogState !== "alert" || (now - lastSnapTime > 4000)) {  
        if (lastLogState !== "alert") {  
          alertTotal++;  
          document.getElementById("alertCount").textContent = alertTotal;  
        }  
        addLog(  
          `${isCritical ? "إنذار مرتفع" : "تحذير"}: رصد هدف طائر (${maxAlertPct}%)`,  
          true,  
          isCritical ? "إنذار مرتفع" : "تحذير",  
          maxAlertPct  
        );  
        lastSnapTime = now;  
        lastLogState = "alert";  
      }  
    } else if (foundBird) {  
      setThreatLevel("bird", "طائر (آمن)", "bird-badge");  
      statusEl.textContent = `✅ تم تمييز طائر / حمامة (${maxBirdPct}%) - آمن`;  
      statusEl.className = "status bird";  
      videoWrap.className = "video-wrap safe-bird";  
      if (lastLogState !== "bird") {  
        birdTotal++;  
        document.getElementById("birdCount").textContent = birdTotal;  
        addLog(`تم تمييز طائر بدون إنذار (${maxBirdPct}%)`, true, "طائر (آمن)", maxBirdPct);  
        lastLogState = "bird";  
      }  
    } else {  
      setThreatLevel("safe", "آمن", "");  
      statusEl.textContent = "المجال آمن — الأجواء خالية";  
      statusEl.className = "status";  
      videoWrap.className = "video-wrap";  
      lastLogState = "safe";  
    }  
  
    requestAnimationFrame(detectLoop);  
  }  
</script>  
</body>  
</html>  
