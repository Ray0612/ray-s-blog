---
title: 文件传输
date: 2026-05-16
comments: false
---

<link rel="stylesheet" href="/css/tools.css">

{% raw %}
<div id="file-share-app">
  <div class="fs-tabs">
    <button class="fs-tab active" onclick="switchTab('email')">📧 邮箱发送</button>
    <button class="fs-tab" onclick="switchTab('code')">🔑 提取码</button>
  </div>

  <div class="fs-quota">
    <div class="fs-quota-head"><span>📊 本月已用流量</span><span id="fs-usage-pct">—</span></div>
    <div class="fs-quota-bar"><div class="fs-quota-inner" id="fs-usage-bar"></div></div>
    <div class="fs-quota-text" id="fs-usage">加载中…</div>
  </div>
  <div id="fs-role" class="fs-role" style="display:none"></div>

  <div id="panel-email" class="panel active">
    <div class="field">
      <label>选择文件</label>
      <input type="file" id="email-file" multiple>
      <div class="file-info" id="email-file-info"></div>
    </div>
    <div class="field">
      <label>收件人邮箱</label>
      <input type="email" id="email-addr" placeholder="请输入对方邮箱地址">
    </div>
    <button class="ts-btn" id="email-btn" onclick="sendEmail()">📤 发送到邮箱</button>
    <div class="fs-hint">≤10MB 直接作为邮件附件发送，<b>不占本月流量</b>；超过 10MB 会转成提取码，对方下载时才计入流量。</div>
    <div class="result" id="email-result"></div>
  </div>

  <div id="panel-code" class="panel">
    <div class="sub-tabs">
      <button class="sub-tab active" onclick="switchSubTab('up')">📤 上传</button>
      <button class="sub-tab" onclick="switchSubTab('down')">📥 下载</button>
    </div>

    <div id="sub-up" class="sub-panel active">
      <div class="field">
        <label>选择文件</label>
        <input type="file" id="code-file" multiple>
        <div class="file-info" id="code-file-info"></div>
      </div>
      <div class="field">
        <label>可下载次数</label>
        <div class="num-picker">
          <button onclick="chg(-1)">−</button>
          <span id="dcnt">3</span>
          <button onclick="chg(1)">+</button>
          <span class="num-hint">人</span>
        </div>
      </div>
      <button class="ts-btn" id="up-btn" onclick="upFile()">📤 上传获取提取码</button>
      <div class="result" id="up-result"></div>
    </div>

    <div id="sub-down" class="sub-panel">
      <div class="field">
        <label>6位提取码</label>
        <input id="code-inp" maxlength="6" placeholder="输入6位提取码" oninput="this.value=this.value.replace(/\D/g,'')">
      </div>
      <button class="ts-btn" id="info-btn" onclick="check()">🔍 查询文件</button>
      <div class="result" id="info-result"></div>
      <div id="down-area" style="display:none">
        <div id="file-list"></div>
        <div style="margin-top:12px;text-align:center;font-size:.8rem;color:var(--card-meta,#999)" id="remain-hint"></div>
      </div>
    </div>
  </div>
</div>

<script>
const API = 'https://files.ray2.asia:7443';

// 管理员 = 登录账号是 ray@ray2.asia；密码输入框已全部移除，权限由服务端校验 token
var IS_ADMIN = false;
function authHeaders(extra) {
  var h = extra || {};
  var tk = localStorage.getItem('ray_auth_token') || window.__rayToken || '';
  if (tk) h['Authorization'] = 'Bearer ' + tk;
  return h;
}
function refreshRole() {
  IS_ADMIN = !!window.__rayIsAdmin;
  var el = document.getElementById('fs-role');
  if (!el) return;
  if (IS_ADMIN) {
    el.style.display = 'block';
    el.innerHTML = '👑 已登录管理员账号，上传上限 <b>100MB</b>（普通用户 50MB）';
  } else if (window.__rayUser) {
    el.style.display = 'block';
    el.innerHTML = '普通用户：上传上限 50MB';
  } else {
    el.style.display = 'none';
  }
  var sizes = document.querySelectorAll('.fs-hint-size');
  for (var i = 0; i < sizes.length; i++) sizes[i].textContent = IS_ADMIN ? '100MB' : '50MB';
}
document.addEventListener('ray:auth', refreshRole);
setTimeout(refreshRole, 300);
setTimeout(refreshRole, 1500);

function attrEsc(s) {
  return String(s == null ? '' : s).replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;');
}

// 解析 Content-Disposition，优先 RFC 5987 的 filename*=UTF-8''
function filenameFromDispo(dispo) {
  if (!dispo) return null;
  var m = /filename\*\s*=\s*UTF-8''([^;\n]+)/i.exec(dispo);
  if (m) {
    var v = m[1].trim().replace(/^"|"$/g, '');
    try { return decodeURIComponent(v); } catch (e) { return v; }
  }
  m = /filename\s*=\s*"([^"]*)"/i.exec(dispo) || /filename\s*=\s*([^;\n]+)/i.exec(dispo);
  if (m) {
    var v2 = m[1].trim().replace(/^"|"$/g, '');
    try { return decodeURIComponent(v2); } catch (e) { return v2; }
  }
  return null;
}

/* 本月流量额度（上传+下载合计 10GB/月） */
function fmtGB(b) { return (b / 1e9).toFixed(2); }
async function loadUsage() {
  var bar = document.getElementById('fs-usage-bar');
  var pctEl = document.getElementById('fs-usage-pct');
  var txt = document.getElementById('fs-usage');
  if (!bar || !txt) return;
  try {
    var d = await (await fetch(API + '/api/usage')).json();
    var used = d.total_bytes || 0;
    var lim = d.limit_bytes || 1;
    var pct = Math.min(100, used / lim * 100);
    bar.style.width = pct.toFixed(2) + '%';
    bar.style.background = pct >= 85 ? '#ef4444' : (pct >= 60 ? '#f59e0b' : 'var(--theme-color,#425aef)');
    pctEl.textContent = pct.toFixed(1) + '%';
    pctEl.style.color = pct >= 85 ? '#ef4444' : (pct >= 60 ? '#f59e0b' : 'inherit');
    var left = Math.max(0, lim - used);
    txt.innerHTML = '已用 <b>' + fmtGB(used) + ' GB</b> / ' + (lim / 1e9).toFixed(0) + ' GB，剩余 <b>'
      + (left / 1e9).toFixed(2) + ' GB</b><br>'
      + '存入 ' + fmtGB(d.in_bytes || 0) + ' GB · 下载 ' + fmtGB(d.out_bytes || 0) + ' GB · 每月 1 日重置';
    if (used >= (d.enforce_at_bytes || lim)) {
      txt.innerHTML = '⚠️ 本月额度已用完，<b>' + (lim / 1e9).toFixed(0) + ' GB</b> 上限，下月 1 日恢复';
    }
  } catch (e) {
    txt.textContent = '流量信息暂时不可用';
  }
}
loadUsage();
let _dc = 3;

function switchTab(t) {
  var tabs = document.querySelectorAll('#file-share-app > .fs-tabs > .fs-tab');
  for (var i = 0; i < tabs.length; i++) {
    tabs[i].classList.toggle('active', tabs[i].textContent.indexOf(t === 'email' ? '邮箱' : '提取') >= 0);
  }
  var panels = document.querySelectorAll('#file-share-app > .panel');
  for (var i = 0; i < panels.length; i++) panels[i].classList.remove('active');
  document.getElementById('panel-' + t).classList.add('active');
}

function switchSubTab(t) {
  var tabs = document.querySelectorAll('.sub-tab');
  for (var i = 0; i < tabs.length; i++) {
    tabs[i].classList.toggle('active', tabs[i].textContent.indexOf(t === 'up' ? '上传' : '下载') >= 0);
  }
  var panels = document.querySelectorAll('.sub-panel');
  for (var i = 0; i < panels.length; i++) panels[i].classList.remove('active');
  document.getElementById('sub-' + t).classList.add('active');
}

function chg(d) {
  _dc = Math.max(1, Math.min(10, _dc + d));
  document.getElementById('dcnt').textContent = _dc;
}

document.getElementById('email-file').onchange = function() { fi(this, 'email-file-info'); };
document.getElementById('code-file').onchange = function() { fi(this, 'code-file-info'); };

function fi(inp, id) {
  var el = document.getElementById(id);
  if (!inp.files || !inp.files[0]) { el.textContent = ''; return; }
  var total = 0, names = [];
  for (var i = 0; i < inp.files.length; i++) {
    total += inp.files[i].size;
    names.push(inp.files[i].name);
  }
  var isAdmin = IS_ADMIN;
  if (!isAdmin && total > 50 * 1024 * 1024) { el.innerHTML = '<span style="color:#e53935">文件总大小超过 50MB 限制（管理员账号可到 100MB）</span>'; inp.value = ''; return; }
  if (isAdmin && total > 100 * 1024 * 1024) { el.innerHTML = '<span style="color:#e53935">超过 100MB 平台硬上限</span>'; inp.value = ''; return; }
  el.innerHTML = '<strong>' + inp.files.length + ' 个文件</strong>，共 ' + sz(total) + '<br>' + names.join('、') + (isAdmin ? '<br><span style="color:#425aef">管理员：上限 100MB</span>' : '');
}

async function sendEmail() {
  var files = document.getElementById('email-file').files;
  var e = document.getElementById('email-addr').value.trim();
  if (!files || files.length === 0) return sr('email', '请选择文件', 'e');
  if (!e) return sr('email', '请填写收件人邮箱', 'e');
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(e)) return sr('email', '邮箱格式不正确', 'e');
  btn('email-btn', 1, '⏳ 上传发送中...');
  var fd = new FormData();
  for (var fi = 0; fi < files.length; fi++) fd.append('file', files[fi]);
  fd.append('email', e);
  try {
    var r = await fetch(API + '/api/send-email', { method: 'POST', body: fd, headers: authHeaders() });
    var d = await r.json();
    if (d.success) sr('email', '✅ ' + d.message, 's');
    else sr('email', '❌ ' + (d.error || '发送失败'), 'e');
  } catch (err) { sr('email', '❌ 网络错误', 'e'); }
  btn('email-btn', 0, '📤 发送到邮箱');
}

async function upFile() {
  var files = document.getElementById('code-file').files;
  if (!files || files.length === 0) return sr('up', '请选择文件', 'e');
  btn('up-btn', 1, '⏳ 上传中...');
  var fd = new FormData();
  for (var fi = 0; fi < files.length; fi++) fd.append('file', files[fi]);
  fd.append('maxDownloads', _dc);
  try {
    var r = await fetch(API + '/api/upload', { method: 'POST', body: fd, headers: authHeaders() });
    var d = await r.json();
    if (d.code) {
      var fileCount = d.files ? d.files.length : 1;
      var totalSize = 0;
      if (d.files) for (var fi = 0; fi < d.files.length; fi++) totalSize += d.files[fi].size;
      sr('up', '<div style="font-size:.9rem;margin-bottom:4px">提取码</div><div style="font-size:2.5rem;font-weight:bold;letter-spacing:8px;margin:4px 0">' + d.code + '</div><div style="font-size:.8rem;opacity:.7">' + fileCount + ' 个文件，共 ' + sz(totalSize) + '<br>可下载 ' + _dc + ' 次</div>', 's');
      loadUsage();
    } else {
      sr('up', '❌ ' + (d.error || '上传失败'), 'e');
    }
  } catch (err) { sr('up', '❌ 网络错误', 'e'); }
  btn('up-btn', 0, '📤 上传获取提取码');
}

async function check() {
  var code = document.getElementById('code-inp').value;
  if (code.length !== 6) return sr('info', '请输入6位提取码', 'e');
  btn('info-btn', 1, '⏳ 查询中...');
  try {
    var r = await fetch(API + '/api/info?code=' + code);
    var d = await r.json();
    if (d.files && d.files.length > 0) {
      sr('info', '📊 剩余下载次数: ' + d.remaining, 's');
      var listHtml = '';
      for (var fi = 0; fi < d.files.length; fi++) {
        listHtml += '<div class="file-item"><span class="file-item-name">📄 ' + d.files[fi].name + '</span><span class="file-item-size">' + sz(d.files[fi].size) + '</span><button class="file-dl-btn" data-code="' + code + '" data-idx="' + fi + '" data-name="' + attrEsc(d.files[fi].name) + '" data-remaining="' + d.remaining + '" data-total="' + d.files.length + '">下载</button></div>';
      }
      document.getElementById('file-list').innerHTML = listHtml;
      document.getElementById('down-area').style.display = 'block';
      document.getElementById('remain-hint').textContent = '剩余下载次数: ' + d.remaining + '，下载全部文件后自动扣减';

      // 绑定下载按钮事件
      var btns = document.querySelectorAll('.file-dl-btn');
      for (var fi = 0; fi < btns.length; fi++) {
        btns[fi].onclick = function() {
          var code = this.dataset.code;
          var idx = this.dataset.idx;
          var remaining = parseInt(this.dataset.remaining);
          var total = parseInt(this.dataset.total);
          downFile(code, idx, remaining, total, this.dataset.name);
        };
      }
    } else {
      sr('info', '❌ ' + (d.error || '无效'), 'e');
      document.getElementById('down-area').style.display = 'none';
    }
  } catch (err) { sr('info', '❌ 网络错误', 'e'); }
  btn('info-btn', 0, '🔍 查询文件');
}

async function downFile(code, idx, remaining, total, knownName) {
  try {
    var r = await fetch(API + '/api/download?code=' + code + '&idx=' + idx);
    if (!r.ok) { var d = await r.json(); alert('❌ ' + (d.error || '下载失败')); return; }
    var blob = await r.blob();
    var dispo = r.headers.get('Content-Disposition') || '';
    var fn = filenameFromDispo(dispo) || knownName || '下载文件';
    var a = document.createElement('a');
    a.href = URL.createObjectURL(blob);
    a.download = fn;
    a.click();
    URL.revokeObjectURL(a.href);
    loadUsage();

    // 所有文件都下载完毕后才扣减次数
    var doneBtns = document.querySelectorAll('.file-dl-btn[style*="opacity:0.4"]');
    var totalBtns = document.querySelectorAll('.file-dl-btn');
    var downloaded = 0;
    for (var i = 0; i < totalBtns.length; i++) {
      if (totalBtns[i].style.opacity === '0.4') downloaded++;
    }

    // 标记当前文件已下载
    for (var i = 0; i < totalBtns.length; i++) {
      if (totalBtns[i].dataset.idx === idx) {
        totalBtns[i].style.opacity = '0.4';
        totalBtns[i].textContent = '✅';
        totalBtns[i].disabled = true;
      }
    }

    downloaded++;

    if (downloaded >= total) {
      // 全部下载完成，扣减次数
      var r2 = await fetch(API + '/api/complete-download', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ code: code }),
      });
      var d2 = await r2.json();
      if (d2.success) {
        if (d2.remaining > 0) {
          document.getElementById('remain-hint').textContent = '✅ 已扣减1次，剩余 ' + d2.remaining + ' 次';
        } else {
          document.getElementById('remain-hint').textContent = '✅ 下载次数已用完，文件已销毁';
        }
      }
    }
  } catch (err) { alert('❌ 下载失败'); }
}

function sr(p, m, t) {
  var el = document.getElementById(p + '-result');
  if (el) { el.className = 'result ' + (t === 's' ? 'success' : 'error'); el.innerHTML = m; }
}

function btn(id, d, t) {
  var b = document.getElementById(id);
  if (b) { b.disabled = d; b.textContent = t; }
}

function sz(b) {
  if (b < 1024) return b + 'B';
  if (b < 1048576) return (b / 1024).toFixed(1) + 'KB';
  return (b / 1048576).toFixed(1) + 'MB';
}
</script>

<style>
#file-share-app .fs-tabs { display:flex; gap:0; margin-bottom:16px; }
.fs-quota { background:var(--card-bg,#fff); border:1px solid var(--border-color,#e5e7eb); border-radius:10px; padding:14px 16px; margin:0 0 16px; }
.fs-quota-head { display:flex; justify-content:space-between; align-items:center; font-size:13px; color:var(--font-color,#374151); margin-bottom:8px; }
#fs-usage-pct { font-size:12px; color:var(--card-meta,#9ca3af); font-variant-numeric:tabular-nums; }
.fs-quota-bar { height:10px; background:#e5e7eb; border-radius:5px; overflow:hidden; }
.fs-quota-inner { height:10px; width:0; background:var(--theme-color,#425aef); border-radius:5px; transition:width .4s; }
.fs-quota-text { font-size:12px; color:var(--card-meta,#9ca3af); margin-top:8px; line-height:1.7; }
.fs-quota-text b { color:var(--font-color,#374151); font-weight:600; }
.fs-role { font-size:12px; color:var(--card-meta,#9ca3af); margin:-8px 0 14px; }
.fs-role b { color:var(--theme-color,#425aef); }
.fs-hint { font-size:12px; color:var(--card-meta,#9ca3af); margin-top:8px; line-height:1.6; }
.fs-hint b { color:var(--font-color,#374151); }
[data-theme="dark"] .fs-quota { background:#1f2937; border-color:#374151; }
[data-theme="dark"] .fs-quota-bar { background:#374151; }
.fs-tab { flex:1; padding:10px; border:1px solid var(--border-color,#ddd); background:var(--card-bg,#f9f9f9); cursor:pointer; font-size:.9rem; color:var(--card-meta,#999); transition:all .2s; text-align:center; }
.fs-tab:first-child { border-radius:6px 0 0 6px; }
.fs-tab:last-child { border-radius:0 6px 6px 0; }
.fs-tab.active { background:var(--theme-color,#425aef); color:#fff; border-color:var(--theme-color,#425aef); }
.sub-tabs { display:flex; gap:0; margin-bottom:16px; }
#file-share-app .sub-tab { flex:1; padding:10px; border:1px solid var(--border-color,#ddd); background:var(--card-bg,#f9f9f9); cursor:pointer; font-size:.9rem; color:var(--card-meta,#999); transition:all .2s; text-align:center; }
#file-share-app .sub-tab:first-child { border-radius:6px 0 0 6px; }
#file-share-app .sub-tab:last-child { border-radius:0 6px 6px 0; }
#file-share-app .sub-tab.active { background:var(--theme-color,#425aef); color:#fff; border-color:var(--theme-color,#425aef); }
.field { margin-bottom:14px; }
.field label { display:block; font-size:.85rem; font-weight:600; margin-bottom:4px; color:var(--font-color,#333); }
.field input[type="file"] { font-size:.85rem; color:var(--font-color,#333); }
.field input[type="file"]::file-selector-button { padding:6px 16px; border:none; border-radius:4px; background:var(--theme-color,#425aef); color:#fff; cursor:pointer; font-size:.85rem; margin-right:10px; }
.field input[type="file"]::file-selector-button:hover { opacity:.85; }
.field input[type="email"], .field input[type="text"] { width:100%; padding:10px 12px; border:1px solid var(--border-color,#ddd); border-radius:6px; font-size:.9rem; background:var(--card-bg,#fff); color:var(--font-color,#333); outline:none; box-sizing:border-box; }
.file-info { font-size:.82rem; color:var(--card-meta,#666); margin-top:4px; }
.num-picker { display:flex; align-items:center; gap:8px; }
.num-picker button { width:36px; height:36px; border-radius:50%; border:1px solid var(--border-color,#ddd); background:var(--card-bg,#fff); font-size:1.2rem; cursor:pointer; display:flex; align-items:center; justify-content:center; color:var(--font-color,#333); }
.num-picker button:hover { background:var(--border-color,#eee); }
.num-picker span { font-size:1.2rem; font-weight:600; min-width:24px; text-align:center; color:var(--font-color,#333); }
.num-hint { font-size:.85rem !important; font-weight:400 !important; color:var(--card-meta,#999) !important; }
.file-item { display:flex; align-items:center; padding:10px 12px; border:1px solid var(--border-color,#eee); border-radius:6px; margin-bottom:6px; gap:8px; }
.file-item-name { flex:1; font-size:.85rem; overflow:hidden; text-overflow:ellipsis; white-space:nowrap; color:var(--font-color,#333); }
.file-item-size { font-size:.8rem; color:var(--card-meta,#999); white-space:nowrap; }
.file-dl-btn { padding:4px 14px; border:none; border-radius:4px; background:var(--theme-color,#425aef); color:#fff; cursor:pointer; font-size:.82rem; white-space:nowrap; }
.file-dl-btn:hover { opacity:.85; }
#code-inp { width:100%; padding:10px 12px; border:1px solid var(--border-color,#ddd); border-radius:6px; font-size:.9rem; background:var(--card-bg,#fff); color:var(--font-color,#333); outline:none; box-sizing:border-box; }
#code-inp:focus { border-color:var(--theme-color,#425aef); }
.sub-panel { display:none; }
.sub-panel.active { display:block; }
#sub-up.sub-panel.active { display:block; }
#sub-down.sub-panel.active { display:block; }
</style>

{% endraw %}
