<!DOCTYPE html>
<html lang="zh-Hant" translate="no">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="google" content="notranslate">
<title>C++ 巢狀迴圈互動教室</title>
<style>
:root{--bg:#f4f7f6;--card:#fff;--tx:#25303b;--mut:#6b7885;--pri:#2980b9;--acc:#e67e22;--ok:#1e9e55;--bad:#c0392b;--bd:#d9e1e8;--hl:#fef3e2;--code:#1e2227;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#14181c;--card:#1f252b;--tx:#e6ebef;--mut:#9aa7b3;--pri:#5dade2;--acc:#f0a04b;--ok:#4cd387;--bad:#ff7b6b;--bd:#35404a;--hl:#3a2d1c;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#14181c;--card:#1f252b;--tx:#e6ebef;--mut:#9aa7b3;--pri:#5dade2;--acc:#f0a04b;--ok:#4cd387;--bad:#ff7b6b;--bd:#35404a;--hl:#3a2d1c;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*,*::before,*::after{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.6 'Segoe UI','Microsoft JhengHei',system-ui,sans-serif}
header{background:linear-gradient(135deg,#2c3e50,#2980b9);color:#fff;padding:10px 18px;display:flex;justify-content:space-between;align-items:center;gap:8px;position:sticky;top:env(safe-area-inset-top,0px);z-index:5}
main{max-width:1180px;margin:18px auto;padding:0 14px}
.slide{display:none;background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:22px}
.slide.on{display:block}
h1,h2{margin:0 0 10px}h2{border-bottom:3px solid var(--pri);padding-bottom:6px}
h3{color:var(--acc);margin:14px 0 6px}
code{font-family:Consolas,monospace;background:var(--hl);padding:1px 6px;border-radius:4px}
.cover{text-align:center;padding:30px 8px}
.btn{border:0;border-radius:8px;padding:8px 16px;font-weight:700;color:#fff;background:var(--pri);cursor:pointer;font-size:.95rem}
.btn.g{background:var(--ok)}.btn.o{background:var(--acc)}.btn.m{background:#7f8c8d}.btn:disabled{opacity:.4;cursor:not-allowed}
.fmt{font:1rem Consolas,monospace;background:var(--code);color:#d8dee9;padding:14px;border-radius:10px;overflow-x:auto;white-space:pre;line-height:1.8}
.fmt b{padding:1px 4px;border-radius:4px;color:#111}.a{background:#7fc8f8}.b{background:#f9d56e}.c{background:#c4a1f0}.d{background:#8de0b0}
.grid3{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin:12px 0}
.st{border:2px solid var(--bd);border-radius:8px;padding:8px;font-size:.92rem}
.st b{display:block;color:var(--pri)}
.dbg{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-top:10px}
.dbg>div{min-width:0}
.card{border:1px solid var(--bd);border-radius:10px;padding:12px;background:var(--card);min-width:0}
.stk .card{margin-bottom:12px}
.ttl{font-weight:700;margin-bottom:8px}
.lab{background:var(--hl);border:2px dashed var(--acc);border-radius:10px;padding:10px 14px;margin:10px 0}
.lab input,.lab select,.fill,textarea{padding:5px 8px;border:2px solid var(--bd);border-radius:6px;background:var(--card);color:var(--tx);font:inherit;font-weight:700}
.lab input{width:64px}textarea{width:100%;min-height:90px;font-weight:400}.fill{width:260px;max-width:100%}
.ctl{display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin:8px 0}
.ctl span{margin-left:auto;color:var(--acc);font-weight:700;font-size:.9rem}
.code{background:var(--code);color:#d8dee9;border-radius:8px;padding:8px 0;font:.9rem Consolas,monospace;overflow-x:auto}
.ln{white-space:pre;padding:2px 12px 2px 0;border-left:4px solid transparent}
.ln i{display:inline-block;width:32px;text-align:right;margin-right:12px;color:#7a8594;font-style:normal}
.ln.on{background:rgba(230,126,34,.3);border-left-color:#f39c12;color:#fff;font-weight:700}
.watch{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;margin:10px 0}
.watch div{border:1px solid var(--bd);border-radius:6px;padding:4px;text-align:center}
.watch small{display:block;color:var(--mut);font-size:.75rem}.watch b{font:700 1rem Consolas,monospace}
.note{background:var(--hl);border-left:4px solid var(--acc);padding:8px 10px;border-radius:0 6px 6px 0;font-size:.92rem;min-height:3.4em}
.con{background:#111417;color:#2ecc71;font:.95rem Consolas,monospace;border-radius:8px;padding:8px 12px;margin-top:10px;min-height:70px}
.con small{display:block;color:#95a5a6;border-bottom:1px solid #2c3e50;margin-bottom:4px}
.con span{white-space:pre-wrap}
svg{width:100%;max-width:400px;display:block;margin:0 auto;font-size:12px}
svg .nd rect,svg .nd polygon{fill:var(--card);stroke:var(--mut);stroke-width:1.6}
svg .nd.on rect,svg .nd.on polygon{fill:var(--hl);stroke:var(--acc);stroke-width:3}
svg text{fill:var(--tx);text-anchor:middle;dominant-baseline:central}
svg .e{fill:none;stroke:var(--mut);stroke-width:1.5}
svg .l{fill:var(--pri);font-weight:700}
svg .grp{fill:none;stroke:var(--acc);stroke-dasharray:5 4}svg .gl{fill:var(--acc)}
.q{margin:10px 0}.q pre{background:var(--code);color:#d8dee9;padding:10px;border-radius:8px;overflow-x:auto;margin:8px 0}
.tag{background:var(--acc);color:#fff;border-radius:10px;padding:1px 8px;font-size:.8rem;margin:0 6px}
.ty{background:var(--pri);color:#fff;border-radius:10px;padding:1px 8px;font-size:.8rem;margin-left:6px}
.opt,.mo{display:block;width:100%;text-align:left;margin:6px 0;padding:8px 12px;border:2px solid var(--bd);border-radius:8px;background:var(--card);color:var(--tx);cursor:pointer;font-size:.95rem}
.opt:hover:not(:disabled){border-color:var(--pri)}.opt.ok,.mo.ok{border-color:var(--ok);background:rgba(39,174,96,.15)}.opt.bad,.mo.bad{border-color:var(--bad);background:rgba(192,57,43,.15)}
.exp{font-size:.9rem;color:var(--mut)}
.score{text-align:center;padding:18px;border:3px solid var(--acc);border-radius:12px;margin-top:12px}
.score strong{font-size:2.4rem;color:var(--acc)}
nav{position:sticky;bottom:0;background:var(--card);border-top:1px solid var(--bd);padding:8px 14px calc(8px + env(safe-area-inset-bottom,0px));display:flex;justify-content:center;align-items:center;gap:12px}
.dots{display:flex;gap:6px}.dots i{width:10px;height:10px;border-radius:50%;background:var(--bd);cursor:pointer}.dots i.on{background:var(--acc)}
@media(max-width:900px){.dbg{grid-template-columns:1fr}.grid3{grid-template-columns:1fr}}
</style>
</head>
<body>
<header><b>C++ 巢狀迴圈互動教室</b><span id="pg"></span></header>
<main>

<section class="slide cover">
  <h1>🪆 巢狀迴圈（for 與 while）</h1>
  <p>概念 → 巢狀 for 逐步除錯 → 巢狀 while 逐步除錯 → 7 題綜合練習</p>
  <div class="card" style="max-width:760px;margin:16px auto;text-align:left">
    <h3 style="margin-top:0">👋 學習引導</h3>
    <p>時鐘的時針走 1 格，分針要走完 60 格——這就是「巢狀迴圈」！本單元每個範例都有<b>左：流程圖、右：程式碼與變數</b>，而且你可以<b>自己修改數字</b>（外層、內層幾次），先預測再按「下一步」驗證。</p>
  </div>
  <button class="btn o" onclick="go(1)">👉 開始學習</button>
</section>

<section class="slide">
  <h2>1. 什麼是巢狀迴圈？</h2>
  <p>在一個迴圈的主體裡，再放進另一個迴圈。<b>外層</b>每走一步，<b>內層</b>就要完整跑完一整圈。</p>
  <div class="dbg">
    <div class="fmt"><b class="a">巢狀 for</b>
for (int i = 1; i &lt;= 3; i++) {      ← 外層
    for (int j = 1; j &lt;= 4; j++) {  ← 內層
        cout &lt;&lt; i * j &lt;&lt; " ";
    }
    cout &lt;&lt; endl;
}</div>
    <div class="fmt"><b class="d">巢狀 while</b>
int i = 1;
while (i &lt;= 3) {                 ← 外層
    <b class="b">int j = 1;</b>               ← 每輪都要重設！
    while (j &lt;= 4) {             ← 內層
        cout &lt;&lt; i * j &lt;&lt; " ";
        j++;
    }
    cout &lt;&lt; endl;  i++;
}</div>
  </div>
  <div class="grid3">
    <div class="st"><b>① 次數相乘</b>內層主體總次數 = 外層次數 × 內層次數（上限固定時）。</div>
    <div class="st"><b>② 內層要重設</b>外層換下一輪時，j 必須重新從 1 開始；while 版要自己寫 <code>int j = 1;</code>。</div>
    <div class="st"><b>③ 內層上限可變</b>寫成 <code>j &lt;= i</code>，每輪內層次數就會 1、2、3… 增加，形成三角形。</div>
  </div>
</section>

<section class="slide">
  <h2>2. 範例①：巢狀 for — 乘法表</h2>
  <p>試試看：先把外層改成 2、內層改成 3，預測輸出，再逐步驗證。</p>
  <div data-lab="for"></div>
</section>

<section class="slide">
  <h2>3. 範例②：巢狀 while — 乘法表</h2>
  <p>注意第 3 行 <code>int j = 1;</code>：每次外層進入新的一輪，內層的 j 都會被<b>重設</b>。</p>
  <div data-lab="while"></div>
</section>

<section class="slide">
  <h2>4. 綜合練習（7 題：3 單選、1 多選、2 填充、1 問答）</h2>
  <p class="exp">單選每題 12 分、多選 14 分、填充每題 14 分、問答 22 分，共 100 分。含素養導向題。</p>
  <div id="quiz"></div>
</section>

</main>
<nav><button class="btn m" id="prev">◀ 上一頁</button><div class="dots" id="dots"></div><button class="btn" id="next">下一頁 ▶</button></nav>

<script>
const esc=s=>s.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
const nz=s=>s.replace(/\s/g,'');
const codeOf=({k,N,M,tri})=>{const u=tri?'i':M;
 return k==='for'?[`for (int i = 1; i <= ${N}; i++) {`,`    for (int j = 1; j <= ${u}; j++) {`,'        cout << i * j << " ";','    }','    cout << endl;','}','cout << "完成";']
 :['int i = 1;',`while (i <= ${N}) {`,'    int j = 1;',`    while (j <= ${u}) {`,'        cout << i * j << " ";','        j++;','    }','    cout << endl;','    i++;','}','cout << "完成";'];};
const LN={for:{ii:0,ci:0,ij:1,cj:1,b:2,uj:1,nl:4,ui:0,end:6},while:{ii:0,ci:1,ij:2,cj:3,b:4,uj:5,nl:7,ui:8,end:10}};

function trace(c){
  const{k,N,M,tri}=c,L=LN[k],S=[];let out='',i=1,j=null,n=0;
  const lim=()=>tri?i:M,P=(node,line,note)=>S.push({node,line,i,j,n,out,note});
  P('ii',L.ii,'外層初始設定：i 設為 1（整個巢狀迴圈只做一次）。');
  while(true){
    const ci=i<=N;
    P('ci',L.ci,`外層判斷 ${i} <= ${N} → ${ci?`true，開始第 ${i} 輪`:'false，整個巢狀迴圈結束'}。`);
    if(!ci)break;
    j=1;P('ij',L.ij,'內層初始設定：j 設為 1（外層每換一輪，j 都要重新從 1 開始）。');
    while(true){
      const cj=j<=lim();
      P('cj',L.cj,`內層判斷 ${j} <= ${lim()} → ${cj?'true，進入內層主體':'false，內層結束'}。`);
      if(!cj)break;
      out+=i*j+' ';n++;P('b',L.b,`輸出 i×j = ${i}×${j} = ${i*j}（內層主體第 ${n} 次執行）。`);
      j++;P('uj',L.uj,`內層更新 j++，j 變成 ${j}，回到內層判斷。`);
    }
    out+='\n';P('nl',L.nl,'內層跑完一整圈，換行。');
    i++;P('ui',L.ui,`外層更新 i++，i 變成 ${i}，回到外層判斷。`);
  }
  out+='完成';P('end',L.end,'外層結束，輸出「完成」。');
  return S;
}
const STAGE={ii:'外層初始設定',ci:'外層判斷',ij:'內層初始設定',cj:'內層判斷',b:'內層主體',uj:'內層 j++',nl:'換行',ui:'外層 i++',end:'結束'};

function flow(uid,c){
  const{N,M,tri}=c;
  const rect=(q,x,y,t,w=130)=>`<g class="nd" data-k="${q}"><rect x="${x-w/2}" y="${y-15}" width="${w}" height="30" rx="6"/><text x="${x}" y="${y}">${t}</text></g>`;
  const dia=(q,x,y,t)=>`<g class="nd" data-k="${q}"><polygon points="${x},${y-24} ${x+64},${y} ${x},${y+24} ${x-64},${y}"/><text x="${x}" y="${y}">${t}</text></g>`;
  const n='<rect class="grp" x="60" y="124" width="285" height="232" rx="10"/><text class="gl" x="300" y="138">內層迴圈</text>'
   +rect('ii',165,24,'i = 1')+dia('ci',165,84,`i &lt;= ${N} ?`)+rect('ij',165,148,'j = 1（每輪重設）',150)+dia('cj',165,212,tri?'j &lt;= i ?':`j &lt;= ${M} ?`)
   +rect('b',165,282,'輸出 i × j')+rect('uj',165,334,'j++')+rect('nl',165,398,'換行 endl')+rect('ui',165,450,'i++')+rect('end',315,84,'結束',90);
  const E=[['M165 39V60'],['M165 108V133','True',183,121],['M165 163V188'],['M165 236V267','True',183,252],['M165 297V319'],['M230 334H330V212H230'],['M101 212H40V398H100','False',70,204],['M165 413V435'],['M100 450H10V84H101'],['M229 84H270','False',250,74]];
  const ed=E.map(e=>`<path class="e" d="${e[0]}" marker-end="url(#${uid}-ar)"/>`+(e[1]?`<text class="l" x="${e[2]}" y="${e[3]}">${e[1]}</text>`:'')).join('');
  return `<svg id="${uid}-svg" viewBox="0 0 360 480"><defs><marker id="${uid}-ar" markerWidth="8" markerHeight="8" refX="7" refY="4" orient="auto"><path d="M0 0L8 4L0 8z" style="fill:var(--mut)"/></marker></defs>${ed}${n}</svg>`;
}
const ctrlHTML=p=>`<div class="ctl"><button class="btn m" id="${p}-reset">⏮ 重置</button><button class="btn" id="${p}-step">⏭ 下一步</button><button class="btn g" id="${p}-auto">▶ 自動播放</button><span id="${p}-cnt"></span></div>`;
function panel(uid,title){
  return `<div class="card"><div class="ttl">🐞 ${title}</div>${ctrlHTML(uid)}<div class="code" id="${uid}-code"></div>
  <div class="watch"><div><small>外層 i</small><b id="${uid}-i"></b></div><div><small>內層 j</small><b id="${uid}-j"></b></div><div><small>內層主體次數</small><b id="${uid}-n"></b></div><div><small>目前階段</small><b id="${uid}-st" style="font-size:.8rem"></b></div></div>
  <div class="note" id="${uid}-note"></div><div class="con"><small>💻 Console 輸出 (cout)</small><span id="${uid}-out"></span></div></div>`;
}
function Dbg(uid,c){
  const T=trace(c),C=codeOf(c),$=s=>document.getElementById(uid+'-'+s);
  return{n:T.length,show(x){
    const s=x<0?null:T[x];
    $('code').innerHTML=C.map((l,y)=>`<div class="ln${s&&s.line===y?' on':''}"><i>${y+1}</i>${esc(l)}</div>`).join('');
    $('i').textContent=s?s.i:'未宣告';$('j').textContent=s&&s.j!==null?s.j:'-';$('n').textContent=s?s.n:0;
    $('st').textContent=s?STAGE[s.node]:'準備開始';
    $('note').textContent=s?s.note:'按「下一步」開始追蹤。';
    $('out').textContent=s?s.out:'';
    document.querySelectorAll(`#${uid}-svg .nd`).forEach(e=>e.classList.toggle('on',!!s&&e.dataset.k===s.node));
  }};
}
const timers=[];
function Ctl(p,ds){
  let idx=-1,t=null;const len=Math.max(...ds.map(d=>d.n)),$=s=>document.getElementById(p+'-'+s);
  const stop=()=>{if(t){clearInterval(t);t=null}const a=$('auto');if(a)a.textContent='▶ 自動播放'};
  function go(n){
    idx=Math.max(-1,Math.min(len-1,n));
    ds.forEach(d=>d.show(idx<0?-1:Math.min(idx,d.n-1)));
    $('cnt').textContent=`步驟：${idx+1} / ${len}`;$('step').disabled=idx>=len-1;
    if(idx>=len-1)stop();
  }
  $('reset').onclick=()=>{stop();go(-1)};
  $('step').onclick=()=>{stop();go(idx+1)};
  $('auto').onclick=()=>{if(t){stop();return}if(idx>=len-1)go(-1);$('auto').textContent='⏸ 暫停';t=setInterval(()=>go(idx+1),600)};
  timers.push(stop);go(-1);return{stop};
}
document.querySelectorAll('[data-lab]').forEach((el,x)=>{
  const k=el.dataset.lab,uid='L'+x;let ctl;
  el.innerHTML=`<div class="lab">🔧 <b>動手改數字：</b>外層 i 跑到 <input class="iN" type="number" min="1" max="5" value="3"> 內層 j 跑到 <input class="iM" type="number" min="1" max="5" value="4"> 內層上限 <select class="iT"><option value="0">固定（j ≤ 內層數字）</option><option value="1">跟著外層（j ≤ i，三角形）</option></select><div class="exp">💡 數字範圍 1～5。先預測「內層主體會執行幾次」，再按「自動播放」驗證！</div></div><div class="dbg area"></div>`;
  const area=el.querySelector('.area'),rd=q=>Math.max(1,Math.min(5,parseInt(el.querySelector(q).value)||1));
  function render(){
    const c={k,N:rd('.iN'),M:rd('.iM'),tri:el.querySelector('.iT').value==='1'};
    el.querySelector('.iN').value=c.N;el.querySelector('.iM').value=c.M;
    if(ctl)ctl.stop();
    area.innerHTML='<div class="stk"><div class="card"><div class="ttl">📊 流程圖（對照右側）</div>'+flow(uid,c)+'</div></div><div class="stk">'+panel(uid,'巢狀 '+k+' 逐步除錯')+'</div>';
    ctl=Ctl(uid,[Dbg(uid,c)]);
  }
  el.querySelectorAll('input,select').forEach(i=>i.addEventListener('change',render));
  render();
});

/* ---------- 綜合練習 ---------- */
const Q=[
{t:'s',p:12,q:'外層 3 次、內層 4 次，下列程式的 * 一共會輸出幾個？',c:'for (int i = 1; i <= 3; i++)\n    for (int j = 1; j <= 4; j++)\n        cout << "*";',o:['7','12','3','4'],a:1,e:'內層主體次數 = 外層次數 × 內層次數 = 3 × 4 = 12。'},
{t:'s',p:12,q:'下列程式的輸出形狀為何？',c:'for (int i = 1; i <= 3; i++) {\n    for (int j = 1; j <= i; j++)\n        cout << "*";\n    cout << endl;\n}',o:['3 行，每行都是 3 個 *','1 行共 6 個 *','第 1、2、3 行分別有 1、2、3 個 *（直角三角形）','第 1、2、3 行分別有 3、2、1 個 *'],a:2,e:'內層上限是 j <= i，i 為 1、2、3 時內層各跑 1、2、3 次，每輪結束換行。'},
{t:'s',p:12,tag:1,q:'【素養題】教室有 4 排座位、每排 5 個座位，要「一排一排」印出座位編號（排-座）。最適合的設計是？',c:'',o:['外層 20 次、內層 20 次，共 400 筆','外層控制排（1～4）、內層控制座位（1～5），共 20 筆','只用一個 while，不需要巢狀','外層控制座位（1～5）、內層控制排（1～4），才會一排一排印出'],a:1,e:'外層一次代表「一排」，內層跑完一圈代表「這一排的 5 個座位」，共 4 × 5 = 20 筆；若內外層對調，會變成一欄一欄印出。'},
{t:'m',p:14,q:'關於巢狀 while 迴圈，哪些敘述正確？（可複選，需全部選對才給分）',o:['內層變數 j 通常要在外層迴圈內重新設為 1','外層執行一次，內層會完整執行一輪','內層 while 結束後，外層迴圈就一定會結束','內層忘了寫 j++，可能造成無窮迴圈'],a:[0,1,3],e:'內層結束後外層只是進入下一輪（要看外層條件），所以第三項錯誤。'},
{t:'f',p:14,q:'下列程式一共會輸出幾個 *？（請填數字）',c:'for (int i = 1; i <= 4; i++)\n    for (int j = 1; j <= i; j++)\n        cout << "*";',f:v=>nz(v)==='10',ans:'10',e:'內層依序跑 1、2、3、4 次：1 + 2 + 3 + 4 = 10。'},
{t:'f',p:14,tag:1,q:'【素養題】製作九九乘法表：每印完一排要換行。請在空格填入正確的敘述（含分號）。',c:'for (int i = 1; i <= 9; i++) {\n    for (int j = 1; j <= 9; j++)\n        cout << i * j << "\\t";\n    ______\n}',f:v=>/endl|\\n/.test(nz(v)),ans:'cout << endl;',e:'換行要放在「內層迴圈結束之後、外層迴圈主體之內」，這樣每一排才會換一次行。'},
{t:'a',p:22,tag:1,q:'【素養題】小華想用巢狀 while 印出 3 排座位（每排 4 個），但他把 j 的初始設定寫在外層 while 的「外面」，結果只有第 1 排有輸出。請說明原因，並說明如何修正。',c:'int i = 1, j = 1;\nwhile (i <= 3) {\n    while (j <= 4) {\n        cout << "座 ";\n        j++;\n    }\n    cout << endl;\n    i++;\n}',kw:[['沒有重設','沒重設','沒有重新','不會重設','仍是5','還是5','變成5','保持5','停在5'],['不成立','false','不會執行','不執行','沒有執行','跳過'],['重設','重新設','歸零','設回1','設為1','設成1','重新從1'],['外層迴圈內','外層while內','外層裡','迴圈裡面','移到','放到','放進','移進']],e:'參考答案：第 1 排結束後 j 變成 5，沒有重設，之後每一輪內層條件 j <= 4 一開始就不成立，內層不再執行。修正：把 int j = 1; 移到外層 while 裡面、內層 while 之前，讓每一排都從 1 重新開始。'}];
const TY={s:'單選',m:'多選',f:'填充',a:'問答'};
let R=[];
function quiz(){
  R=[];
  document.getElementById('quiz').innerHTML=Q.map((q,qi)=>{
    let body='';
    if(q.t==='s')body=q.o.map((o,oi)=>`<button class="opt" data-q="${qi}" data-o="${oi}">${'ABCD'[oi]}. ${esc(o)}</button>`).join('');
    if(q.t==='m')body=q.o.map((o,oi)=>`<label class="mo"><input type="checkbox" value="${oi}"> ${'ABCD'[oi]}. ${esc(o)}</label>`).join('')+`<button class="btn sub" data-q="${qi}">提交本題</button>`;
    if(q.t==='f')body=`<input class="fill" placeholder="請輸入答案"> <button class="btn sub" data-q="${qi}">提交本題</button>`;
    if(q.t==='a')body=`<textarea placeholder="請用文字說明原因與修正方式…"></textarea><button class="btn sub" data-q="${qi}">提交本題</button>`;
    return `<div class="card q" id="q${qi}"><b>第 ${qi+1} 題</b><span class="ty">${TY[q.t]}</span>${q.tag?'<span class="tag">🌟 素養導向</span>':''}　${q.q}${q.c?`<pre>${esc(q.c)}</pre>`:''}${body}<div class="exp" id="ex${qi}"></div></div>`;
  }).join('')+'<div id="res"></div>';
}
function done(qi,e,fb){
  R[qi]=e;const q=Q[qi];
  document.querySelectorAll(`#q${qi} button,#q${qi} input,#q${qi} textarea`).forEach(x=>x.disabled=true);
  document.getElementById('ex'+qi).textContent=`${e===q.p?'✅ 完全正確':e>0?'🟡 部分得分':'❌ 未答對'}（${Math.round(e*10)/10} / ${q.p} 分）　${fb||''}${q.e}`;
  if(Q.every((_,k)=>R[k]!==undefined)){
    const sc=Math.round(R.reduce((a,b)=>a+b,0)),full=Q.filter((q,k)=>R[k]===q.p).length;
    document.getElementById('res').innerHTML=`<div class="score"><div>🎉 測驗完成</div><strong>${sc} 分</strong><div>完全答對 ${full} / ${Q.length} 題</div><p>${sc>=85?'太棒了，巢狀迴圈觀念非常紮實！':sc>=60?'不錯！回到範例改改數字，多追蹤幾次會更熟。':'沒關係，建議回到範例，用不同的數字再逐步除錯一次。'}</p><p class="exp">（問答題為關鍵字初步評分，建議由老師再批閱。）</p><button class="btn o" id="retry">🔁 重新作答</button></div>`;
    document.getElementById('res').scrollIntoView({behavior:'smooth',block:'center'});
  }
}
function grade(qi){
  const q=Q[qi],box=document.getElementById('q'+qi);let e=0,fb='';
  if(q.t==='m'){
    const sel=[...box.querySelectorAll('input:checked')].map(x=>+x.value);if(!sel.length)return;
    e=sel.length===q.a.length&&q.a.every(k=>sel.includes(k))?q.p:0;
    box.querySelectorAll('.mo').forEach((l,k)=>{if(q.a.includes(k))l.classList.add('ok');else if(sel.includes(k))l.classList.add('bad')});
  }else if(q.t==='f'){
    const v=box.querySelector('input').value;if(!v.trim())return;
    e=q.f(v)?q.p:0;fb=e?'':`正確答案：${q.ans}。`;
  }else{
    const v=nz(box.querySelector('textarea').value);if(!v)return;
    const m=q.kw.filter(g=>g.some(w=>v.includes(nz(w)))).length;
    e=q.p*m/q.kw.length;fb=`命中 ${m} / ${q.kw.length} 個關鍵觀念。`;
  }
  done(qi,e,fb);
}
document.getElementById('quiz').addEventListener('click',e=>{
  const b=e.target.closest('.opt');
  if(b){
    const qi=+b.dataset.q,oi=+b.dataset.o,q=Q[qi];if(R[qi]!==undefined)return;
    document.querySelectorAll(`#q${qi} .opt`).forEach((x,k)=>{if(k===q.a)x.classList.add('ok');else if(k===oi)x.classList.add('bad')});
    done(qi,oi===q.a?q.p:0);
  }
  const s=e.target.closest('.sub');
  if(s&&R[+s.dataset.q]===undefined)grade(+s.dataset.q);
  if(e.target.id==='retry')quiz();
});
quiz();

/* ---------- 簡報導覽 ---------- */
const S=[...document.querySelectorAll('.slide')];let cur=0;
const dots=document.getElementById('dots');
dots.innerHTML=S.map((_,i)=>`<i data-i="${i}"></i>`).join('');
dots.onclick=e=>{if(e.target.dataset.i)go(+e.target.dataset.i)};
function go(n){
  timers.forEach(f=>f());cur=Math.max(0,Math.min(S.length-1,n));
  S.forEach((s,i)=>s.classList.toggle('on',i===cur));
  [...dots.children].forEach((d,i)=>d.classList.toggle('on',i===cur));
  document.getElementById('pg').textContent=`第 ${cur+1} / ${S.length} 頁`;
  document.getElementById('prev').disabled=cur===0;document.getElementById('next').disabled=cur===S.length-1;
  window.scrollTo({top:0});
}
document.getElementById('prev').onclick=()=>go(cur-1);
document.getElementById('next').onclick=()=>go(cur+1);
document.addEventListener('keydown',e=>{if(e.target.matches('input,textarea,select'))return;if(e.key==='ArrowRight')go(cur+1);if(e.key==='ArrowLeft')go(cur-1)});
go(0);
</script>
</body>
</html>
