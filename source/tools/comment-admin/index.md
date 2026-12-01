---
title: 评论管理
date: 2026-05-14
comments: false
---

<style>
.admin-box{max-width:600px;margin:40px auto;text-align:center}
.cmt-item{padding:16px;border:1px solid var(--border-color,#eee);border-radius:8px;margin-bottom:12px;text-align:left}
.cmt-meta{font-size:.85rem;color:var(--text-meta,#999);margin-bottom:6px}
.cmt-text{font-size:.9rem;margin-bottom:8px;white-space:pre-wrap}
.cmt-del{padding:4px 16px;border:1px solid #e53935;color:#e53935;border-radius:4px;cursor:pointer;font-size:.8rem;background:none}
.cmt-del:hover{background:#e53935;color:#fff}
#login-area,#admin-area{display:none}
</style>

<div id="login-area" class="admin-box">
  <h3>🔑 评论管理</h3>
  <p id="need-login" style="font-size:.9rem;color:var(--text-meta,#999)">请先用管理员账号 ray@ray2.asia 登录</p>
</div>

<div id="admin-area">
  <h3>📋 评论管理</h3>
  <div id="cmt-list"></div>
</div>

<script>
// 管理员身份改为「登录账号 = ray@ray2.asia」，不再有密码输入框
var API = 'https://comment.ray2.asia';

function authHeaders(extra) {
  var h = extra || {};
  var tk = localStorage.getItem('ray_auth_token') || window.__rayToken || '';
  if (tk) h['Authorization'] = 'Bearer ' + tk;
  return h;
}

function boot() {
  if (!window.__rayIsAdmin) {
    document.getElementById('login-area').style.display = 'block';
    document.getElementById('need-login').textContent = window.__rayUser
      ? '当前账号不是管理员，请用 ray@ray2.asia 登录'
      : '请先用管理员账号 ray@ray2.asia 登录';
    return;
  }
  document.getElementById('login-area').style.display = 'none';
  load();
}

function load() {
  fetch(API + '/api/admin', {
    method: 'POST',
    headers: authHeaders({ 'Content-Type': 'application/json' }),
    body: JSON.stringify({ action: 'list' })
  }).then(function (r) {
    if (!r.ok) throw new Error('HTTP ' + r.status);
    return r.json();
  }).then(function (list) {
    document.getElementById('admin-area').style.display = 'block';
    var html = '';
    (list || []).forEach(function (c) {
      var d = new Date(c.created_at);
      html += '<div class="cmt-item"><div class="cmt-meta">' + esc(c.nick) + ' · ' + d.toLocaleString() + ' · ' + c.url + '</div><div class="cmt-text">' + esc(c.content) + '</div><button class="cmt-del" onclick="delCmt(' + c.id + ')">🗑️ 删除</button></div>';
    });
    if (!html) html = '<p style="color:var(--text-meta,#999)">暂无评论</p>';
    document.getElementById('cmt-list').innerHTML = html;
  }).catch(function () {
    document.getElementById('login-area').style.display = 'block';
    document.getElementById('need-login').textContent = '评论服务暂不可用（comment.ray2.asia 无解析）';
  });
}

function delCmt(id) {
  if (!confirm('确定删除？')) return;
  fetch(API + '/api/admin', {
    method: 'POST',
    headers: authHeaders({ 'Content-Type': 'application/json' }),
    body: JSON.stringify({ action: 'delete', id: id })
  }).then(function (r) { return r.json(); }).then(function (d) {
    if (d.success) { load(); } else { alert('删除失败'); }
  }).catch(function () { alert('网络错误'); });
}

function esc(s) {
  return String(s == null ? '' : s).replace(/&/g, '&amp;').replace(/</g, '&lt;').replace(/>/g, '&gt;').replace(/"/g, '&quot;');
}

document.addEventListener('ray:auth', boot);
setTimeout(boot, 500);
setTimeout(boot, 1800);
</script>
