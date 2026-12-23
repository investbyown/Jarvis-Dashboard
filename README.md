# Jarvis-Dashboard

<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#071426">
<title>JARVIS · Personal Command Centre</title>
<style>
:root{color-scheme:dark;--bg:#06101e;--panel:#0d2036;--line:#1d4566;--blue:#62c7ff;--muted:#91abc2;--white:#edf7ff}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(ellipse at 50% -20%,#17436b 0%,#09182a 42%,var(--bg) 78%);color:var(--white);font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;min-height:100vh;padding:env(safe-area-inset-top) 16px calc(28px + env(safe-area-inset-bottom))}
main{max-width:680px;margin:auto}.top{display:flex;justify-content:space-between;align-items:center;padding:22px 2px 18px}.eyebrow{font-size:10px;letter-spacing:2.6px;color:var(--blue);font-weight:700}.status{font-size:10px;color:#8ee6c0;letter-spacing:1px}.hero{text-align:center;padding:25px 12px 24px;border:1px solid #1b4567;border-radius:22px;background:linear-gradient(145deg,#102b47d9,#09192be8);box-shadow:0 18px 50px #0005}
.orb{width:108px;height:108px;margin:0 auto 18px;border-radius:50%;display:grid;place-items:center;border:1px solid #60caff88;background:radial-gradient(circle,#25628b 0%,#123553 45%,#09192b 72%);box-shadow:0 0 25px #39aaff55,inset 0 0 25px #6ccfff44;position:relative}.orb:before,.orb:after{content:"";position:absolute;border:1px solid #65caff55;border-radius:50%;inset:-8px}.orb:after{inset:-16px;border-color:#65caff22}.orb span{font-size:34px;color:#c9efff;text-shadow:0 0 16px #54caff}
h1{font-size:29px;letter-spacing:7px;margin:0 0 6px;color:#e8f7ff} .sub{font-size:10px;letter-spacing:2px;color:var(--muted)}.clock{font-size:25px;letter-spacing:2px;margin:17px 0 3px;font-variant-numeric:tabular-nums}.date{font-size:12px;color:var(--muted)}
.primary{display:block;text-decoration:none;text-align:center;background:linear-gradient(90deg,#1684c8,#36b8ed);color:#031321;font-weight:800;padding:15px;border-radius:13px;margin-top:20px;letter-spacing:.5px}
.section{font-size:11px;letter-spacing:2px;color:var(--blue);margin:25px 2px 11px;font-weight:700}.grid{display:grid;grid-template-columns:1fr 1fr;gap:10px}.tile{background:linear-gradient(145deg,#10263e,#0a192b);border:1px solid var(--line);border-radius:15px;padding:15px;text-decoration:none;color:var(--white);min-height:102px}.ico{font-size:22px;margin-bottom:9px}.tile b{display:block;font-size:14px}.tile small{display:block;color:var(--muted);font-size:11px;margin-top:4px;line-height:1.4}
.panel{background:#0b1c30;border:1px solid var(--line);border-radius:15px;padding:15px}.row{display:flex;gap:8px}.row input{min-width:0;flex:1}.input,button{font:inherit}.input{background:#071426;border:1px solid #244a68;border-radius:10px;padding:12px;color:var(--white);width:100%;outline:none}.add{border:0;border-radius:10px;padding:0 16px;background:#36b8ed;color:#041522;font-weight:800}.task{display:flex;align-items:center;gap:10px;padding:11px 2px;border-bottom:1px solid #1b344d;font-size:13px}.task:last-child{border:0}.task input{accent-color:#39b8ee;width:18px;height:18px}.task.done span{text-decoration:line-through;color:#7892a9}.delete{margin-left:auto;color:#9bb4c9;background:none;border:0;font-size:18px;padding:0 6px}.note{color:var(--muted);font-size:11px;line-height:1.5;margin:18px 4px 0}.foot{text-align:center;color:#58738d;font-size:9px;letter-spacing:1.5px;padding:25px 0 5px}
</style>
</head>
<body>
<main>
 <div class="top"><div class="eyebrow">PERSONAL AI SYSTEM</div><div class="status">● LOCAL DASHBOARD</div></div>
 <section class="hero">
  <div class="orb"><span>✧</span></div>
  <h1>J.A.R.V.I.S.</h1><div class="sub">PERSONAL COMMAND CENTRE</div>
  <div class="clock" id="clock">--:--</div><div class="date" id="date"></div>
  <a class="primary" href="https://chatgpt.com/" target="_blank" rel="noopener">OPEN AI ASSISTANT ↗️</a>
 </section>
 <div class="section">QUICK ACCESS</div>
 <div class="grid">
  <a class="tile" href="shortcuts://run-shortcut?name=JARVIS"><div class="ico">🎙️</div><b>Voice Command</b><small>Launch your JARVIS shortcut</small></a>
  <a class="tile" href="https://chatgpt.com/" target="_blank" rel="noopener"><div class="ico">🧠</div><b>Ask AI</b><small>Chat, plan and research</small></a>
  <a class="tile" href="reminders://"><div class="ico">☑️</div><b>Reminders</b><small>Open Apple Reminders</small></a>
  <a class="tile" href="calshow://"><div class="ico">📅</div><b>Calendar</b><small>Open your calendar</small></a>
 </div>
 <div class="section">MY TASKS</div>
 <section class="panel">
  <div class="row"><input id="newTask" class="input" placeholder="Add a task…" maxlength="100"><button class="add" id="add">ADD</button></div>
  <div id="tasks" aria-live="polite"></div>
 </section>
 <p class="note">Your task list is saved in this browser on this iPhone. This first version does not send commands to apps or run AI inside the dashboard. Use the AI Assistant tile to open ChatGPT.</p>
 <div class="foot">JARVIS 1.0 · BUILT FOR YOUR IPHONE</div>
</main>
<script>
const $=id=>document.getElementById(id);
function tick(){const d=new Date();$('clock').textContent=d.toLocaleTimeString([], {hour:'2-digit',minute:'2-digit'});$('date').textContent=d.toLocaleDateString([], {weekday:'long',day:'numeric',month:'long',year:'numeric'});}
tick();setInterval(tick,1000);
let tasks=[];try{tasks=JSON.parse(localStorage.getItem('jarvis_tasks')||'[]')}catch(e){}
function save(){localStorage.setItem('jarvis_tasks',JSON.stringify(tasks));render()}
function render(){const root=$('tasks');root.innerHTML='';if(!tasks.length){root.innerHTML='<div style="color:#91abc2;font-size:12px;padding:15px 2px 3px">No tasks yet. Add your first task above.</div>';return}
tasks.forEach((t,i)=>{const row=document.createElement('div');row.className='task'+(t.done?' done':'');const cb=document.createElement('input');cb.type='checkbox';cb.checked=t.done;cb.addEventListener('change',()=>{tasks[i].done=cb.checked;save()});const label=document.createElement('span');label.textContent=t.text;const del=document.createElement('button');del.className='delete';del.textContent='×';del.setAttribute('aria-label','Delete task');del.addEventListener('click',()=>{tasks.splice(i,1);save()});row.append(cb,label,del);root.append(row)})}
function add(){const v=$('newTask').value.trim();if(!v)return;tasks.push({text:v,done:false});$('newTask').value='';save()}
$('add').addEventListener('click',add);$('newTask').addEventListener('keydown',e=>{if(e.key==='Enter')add()});render();
</script>
</body></html>