# hello
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>이서연 | 재무회계 포트폴리오</title>
<meta name="description" content="가톨릭대학교 회계학과 3학년 이서연의 포트폴리오">
<style>
:root{
  --bg:#fffdfd;--surface:#fff;--soft:#f4f9fd;--text:#26303b;--muted:#5d6b7c;
  --pink:#f8c8d8;--pink-d:#c2527c;--sky:#bfe3f7;--sky-d:#2f78a6;--line:#e3ebf2;--head:rgba(255,253,253,.94);--on:#26303b;
  box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme: dark){
  :root:not([data-theme="light"]){--bg:#171b21;--surface:#1f252d;--soft:#1b2027;--text:#eef2f6;--muted:#a9b4c1;--pink:#5a3342;--pink-d:#f4a9c4;--sky:#25455a;--sky-d:#8fcdf0;--line:#2c343e;--head:rgba(23,27,33,.94);--on:#fff}
}
:root[data-theme="dark"]{--bg:#171b21;--surface:#1f252d;--soft:#1b2027;--text:#eef2f6;--muted:#a9b4c1;--pink:#5a3342;--pink-d:#f4a9c4;--sky:#25455a;--sky-d:#8fcdf0;--line:#2c343e;--head:rgba(23,27,33,.94);--on:#fff}
html{scroll-padding-top:calc(env(safe-area-inset-top,0px) + 64px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--text);font-family:"Noto Sans KR","Apple SD Gothic Neo","Malgun Gothic",system-ui,-apple-system,sans-serif;line-height:1.7;word-break:keep-all}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:var(--head);z-index:30}
a{color:inherit}
.wrap{max-width:1040px;margin:0 auto;padding:0 20px}
header{position:sticky;top:env(safe-area-inset-top,0px);z-index:20;background:var(--head);border-bottom:1px solid var(--line)}
header .wrap{display:flex;align-items:center;justify-content:space-between;height:56px}
.logo{font-weight:800;text-decoration:none}
nav{display:flex;gap:2px}
nav a{text-decoration:none;color:var(--muted);font-size:.9rem;padding:8px 10px;border-radius:999px;min-height:40px;display:inline-flex;align-items:center}
nav a:hover{background:var(--soft);color:var(--text)}
:focus-visible{outline:3px solid var(--sky-d);outline-offset:2px}

.hero{padding:72px 0 80px;background-color:var(--bg);background-image:repeating-linear-gradient(0deg,transparent 0 39px,var(--sky) 39px 40px)}
.hero .wrap{background:linear-gradient(90deg,var(--bg) 55%,transparent);padding-top:12px;padding-bottom:12px}
.role{color:var(--muted);margin:0 0 6px;font-weight:500}
.hero h1{font-size:clamp(2.4rem,9vw,4.6rem);line-height:1.15;margin:0 0 14px;font-weight:800;letter-spacing:-.02em;display:inline-block;background:linear-gradient(transparent 60%,var(--pink) 60%)}
.tagline{font-size:clamp(1.05rem,3.4vw,1.3rem);max-width:30em;margin:0 0 28px}
.btns{display:flex;flex-wrap:wrap;gap:10px}
.btn{display:inline-flex;align-items:center;justify-content:center;min-height:48px;padding:0 22px;border-radius:12px;font-weight:700;font-size:.95rem;text-decoration:none;border:1.5px solid var(--text);background:var(--surface);color:var(--text);cursor:pointer;font-family:inherit}
.btn.main{background:var(--pink);border-color:var(--pink);color:var(--on)}
.btn.sky{background:var(--sky);border-color:var(--sky);color:var(--on)}

section{padding:64px 0}
h2{font-size:clamp(1.6rem,5vw,2.1rem);margin:0 0 28px;font-weight:800;display:inline-block;border-bottom:6px solid var(--sky)}
.tint{background:var(--soft)}
.grid2{display:grid;gap:20px;grid-template-columns:1fr}
.box{background:var(--surface);border:1px solid var(--line);border-radius:16px;padding:22px}
.box h3{margin:0 0 10px;font-size:1.05rem}
.box p,.box li{color:var(--muted);margin:2px 0;font-size:.95rem}
.box ul{margin:0;padding-left:1.1em}
.skills{display:grid;gap:14px;margin-top:20px}
.skill{background:var(--surface);border:1px solid var(--line);border-left:6px solid var(--pink);border-radius:12px;padding:16px 18px}
.skill:nth-child(2){border-left-color:var(--sky)}
.skill b{display:block}
.skill p{color:var(--muted);margin:2px 0;font-size:.95rem}

.cards{display:grid;gap:18px;grid-template-columns:1fr}
.card{background:var(--surface);border:1px solid var(--line);border-radius:20px;padding:24px;display:flex;flex-direction:column;gap:12px}
.card h3{margin:0;font-size:1.2rem}
.meta{color:var(--muted);font-size:.88rem;margin:0}
.kpi{background:var(--pink);color:var(--on);border-radius:14px;padding:12px 16px;font-weight:700}
.card:nth-child(2) .kpi{background:var(--sky)}
.kpi small{display:block;font-weight:500}
.tags{display:flex;flex-wrap:wrap;gap:6px;margin:0;padding:0;list-style:none}
.tags li{font-size:.8rem;padding:2px 10px;border-radius:999px;background:var(--soft);border:1px solid var(--line)}
.card .btn{margin-top:auto;min-height:44px;width:100%}

/* 작업실 */
.lab{display:grid;gap:20px;grid-template-columns:1fr}
.stage{background:var(--surface);border:1px solid var(--line);border-radius:20px;padding:14px}
.stage svg{display:block;width:100%;height:auto}
.panel{background:var(--surface);border:1px solid var(--line);border-radius:20px;padding:20px;display:flex;flex-direction:column;gap:18px}
.panel label,.panel .lbl{font-weight:700;font-size:.95rem;display:block}
.panel input[type=range]{width:100%;min-height:32px;accent-color:var(--sky-d)}
.readout{color:var(--muted);font-size:.9rem;margin:0}
.seg{display:flex;gap:8px}
.seg .btn{flex:1;min-height:44px}
.seg .btn[aria-pressed="true"]{background:var(--pink);border-color:var(--pink);color:var(--on)}
.switch{display:flex;align-items:center;gap:10px;min-height:44px;font-weight:700}
.switch input{width:22px;height:22px;accent-color:var(--pink-d)}
.hint{color:var(--muted);font-size:.85rem;margin:0}
.sv-a{fill:var(--sky-d)}
.sv-l{fill:var(--c1)}
.sv-e{fill:var(--c2)}
.sv-t{fill:var(--text);font:700 13px "Noto Sans KR",sans-serif}
.sv-s{fill:var(--muted);font:500 11px "Noto Sans KR",sans-serif}
.sv-line{stroke:var(--line);stroke-width:2}
.sv-base{stroke:var(--text);stroke-width:2}
.sv-dash{stroke:var(--pink-d);stroke-width:2;stroke-dasharray:6 6;fill:none}
.pal-pink{--c1:var(--pink);--c2:var(--sky)}
.pal-sky{--c1:var(--sky);--c2:var(--pink)}
/* 움직임: 사용자가 켰을 때만 동작 */
.motion-on .sv-dash{animation:flow 1.2s linear infinite}
.motion-on .sv-l,.motion-on .sv-e{animation:soft 2.4s ease-in-out infinite alternate}
@keyframes flow{to{stroke-dashoffset:-24}}
@keyframes soft{from{opacity:1}to{opacity:.72}}

.contact{text-align:center}
.contact p{color:var(--muted);margin:0 0 22px}
.mail{display:inline-flex;flex-wrap:wrap;align-items:center;justify-content:center;gap:10px;margin-bottom:22px}
.mail code{font-family:inherit;font-weight:700;font-size:1.1rem;word-break:break-all}
.contact .btns{justify-content:center}
footer{padding:28px 0;text-align:center;color:var(--muted);font-size:.85rem}

.toast{position:fixed;left:50%;bottom:calc(env(safe-area-inset-bottom,0px) + 24px);transform:translateX(-50%);background:var(--text);color:var(--bg);padding:10px 18px;border-radius:999px;font-size:.9rem;display:none;z-index:60}
.toast.on{display:block}

.modal{position:fixed;inset:0;background:rgba(20,28,38,.6);display:none;align-items:flex-end;justify-content:center;z-index:50}
.modal.open{display:flex}
.sheet{background:var(--surface);width:100%;max-width:620px;max-height:88vh;overflow:auto;border-radius:24px 24px 0 0;padding:26px 22px calc(env(safe-area-inset-bottom,0px) + 26px)}
.sheet h3{margin:0 0 4px;font-size:1.3rem}
.sheet h4{margin:18px 0 6px;font-size:1rem;color:var(--sky-d)}
.sheet p,.sheet li{color:var(--muted);margin:2px 0}
.sheet ul{padding-left:1.1em;margin:0}
.sheet .btn{width:100%;margin-top:12px}
.sheet .btn.first{margin-top:22px}

@media (min-width:720px){
  .grid2{grid-template-columns:1fr 1fr}
  .skills{grid-template-columns:repeat(3,1fr)}
  .cards{grid-template-columns:repeat(3,1fr)}
  .lab{grid-template-columns:1.3fr 1fr}
  .modal{align-items:center}
  .sheet{border-radius:24px}
}
@media (max-width:520px){nav a{padding:8px 7px;font-size:.82rem}.btn{flex:1 1 100%}.hero .wrap{background:var(--bg)}}
</style>
</head>
<body>
<header>
  <div class="wrap">
    <a class="logo" href="#top">이서연</a>
    <nav aria-label="섹션 이동">
      <a href="#about">소개</a><a href="#projects">프로젝트</a><a href="#lab">작업실</a><a href="#contact">연락처</a>
    </nav>
  </div>
</header>

<main id="top">
  <section class="hero" aria-label="인사">
    <div class="wrap">
      <p class="role">가톨릭대학교 회계학과 3학년 · 사기업 재무회계팀 지원</p>
      <h1>이서연</h1>
      <p class="tagline">꼼꼼한 분석력과 정확성으로 기업의 투명한 성장을 돕는 전문가입니다.</p>
      <div class="btns">
        <a class="btn main" href="#" data-todo="1">이력서 보기</a>
        <a class="btn sky" href="https://github.com/" target="_blank" rel="noopener">GitHub</a>
        <a class="btn" href="https://www.linkedin.com/" target="_blank" rel="noopener">LinkedIn</a>
      </div>
    </div>
  </section>

  <section id="about" class="tint">
    <div class="wrap">
      <h2>소개</h2>
      <div class="grid2">
        <div class="box">
          <h3>전공 · 학점</h3>
          <p>가톨릭대학교 회계학과 3학년. 재무회계와 원가관리회계를 중심으로 배우고 있습니다.</p>
          <p>학점 3.3</p>
        </div>
        <div class="box">
          <h3>자격증 · 어학</h3>
          <ul>
            <li>컴퓨터활용능력 2급</li>
            <li>DELF B1</li>
            <li>TOEIC 880점</li>
          </ul>
        </div>
        <div class="box">
          <h3>대외활동</h3>
          <ul>
            <li>영자신문사 부원 1년</li>
            <li>영자신문사 편집국장 1년 6개월</li>
          </ul>
        </div>
        <div class="box">
          <h3>수상</h3>
          <ul><li>교내 DESIGN학년제 수상 (상금 100만원)</li></ul>
        </div>
      </div>
      <div class="skills" aria-label="핵심 역량">
        <div class="skill"><b>재무제표 분석</b><p>비율 분석으로 기업의 재무 상태와 이익 흐름을 해석합니다.</p></div>
        <div class="skill"><b>정확한 검증</b><p>숫자가 맞을 때까지 대조하고, 차이의 원인을 끝까지 찾습니다.</p></div>
        <div class="skill"><b>소통과 편집</b><p>편집국장 경험으로 팀의 일정과 결과물을 조율합니다.</p></div>
      </div>
    </div>
  </section>

  <section id="projects">
    <div class="wrap">
      <h2>프로젝트</h2>
      <div class="cards">
        <article class="card">
          <h3>교내 DESIGN학년제</h3>
          <p class="meta">기간 입력 필요</p>
          <p class="meta">내 역할: 입력 필요</p>
          <div class="kpi">수상 · 상금 100만원<small>교내 DESIGN학년제</small></div>
          <ul class="tags"><li>사용 툴 입력 필요</li></ul>
          <button class="btn" type="button" data-open="m1">상세보기</button>
        </article>
        <article class="card">
          <h3>영자신문사 편집국장</h3>
          <p class="meta">영자신문사 활동 2년 6개월 중 1년 6개월</p>
          <p class="meta">내 역할: 편집국장</p>
          <div class="kpi">부원 1년 → 편집국장 1년 6개월<small>편집 총괄 경험</small></div>
          <ul class="tags"><li>편집</li><li>영문 기사</li><li>팀 운영</li></ul>
          <button class="btn" type="button" data-open="m2">상세보기</button>
        </article>
        <article class="card">
          <h3>상장사 재무비율 분석 (예시)</h3>
          <p class="meta">기간 입력 필요</p>
          <p class="meta">내 역할: 데이터 정리, 비율 산출</p>
          <div class="kpi">성과 수치 입력 필요<small>실제 프로젝트로 교체해 주세요</small></div>
          <ul class="tags"><li>Excel</li><li>DART</li></ul>
          <button class="btn" type="button" data-open="m3">상세보기</button>
        </article>
      </div>
    </div>
  </section>

  <section id="lab" class="tint">
    <div class="wrap">
      <h2>SVG 작업실</h2>
      <div class="lab">
        <div class="stage" id="stage">
          <svg id="bs" class="pal-pink" viewBox="0 0 360 240" role="img" aria-label="자산이 부채와 자본의 합과 같음을 보여주는 막대 그림">
            <title>자산 = 부채 + 자본</title>
            <line class="sv-line" x1="20" y1="30" x2="340" y2="30"/>
            <rect class="sv-a" x="50" y="40" width="90" height="160" rx="8"/>
            <rect id="rl" class="sv-l" x="220" y="40" width="90" height="80" rx="8"/>
            <rect id="re" class="sv-e" x="220" y="120" width="90" height="80" rx="8"/>
            <path class="sv-dash" d="M140 120 H220"/>
            <line class="sv-base" x1="20" y1="200" x2="340" y2="200"/>
            <text class="sv-t" x="95" y="224" text-anchor="middle">자산</text>
            <text class="sv-t" x="265" y="224" text-anchor="middle">부채 + 자본</text>
            <text id="tl" class="sv-s" x="265" y="84" text-anchor="middle">부채 50%</text>
            <text id="te" class="sv-s" x="265" y="164" text-anchor="middle">자본 50%</text>
            <text class="sv-s" x="95" y="124" text-anchor="middle" style="fill:#fff">100</text>
          </svg>
        </div>
        <div class="panel">
          <div>
            <label for="debt">부채 비율</label>
            <input type="range" id="debt" min="0" max="100" step="5" value="50">
            <p class="readout" id="out">부채 50% · 자본 50% · 합계 100%</p>
          </div>
          <div>
            <span class="lbl" id="pl">색 배치</span>
            <div class="seg" role="group" aria-labelledby="pl">
              <button class="btn" type="button" data-pal="pink" aria-pressed="true">분홍 부채</button>
              <button class="btn" type="button" data-pal="sky" aria-pressed="false">하늘 부채</button>
            </div>
          </div>
          <div>
            <label class="switch"><input type="checkbox" id="motion"> 움직임 켜기</label>
            <p class="hint" id="mh">기본값은 꺼짐입니다. 켜면 이 그림에만 적용됩니다.</p>
          </div>
          <button class="btn" type="button" id="reset">처음 상태로</button>
        </div>
      </div>
    </div>
  </section>

  <section id="contact" class="contact">
    <div class="wrap">
      <h2>연락처</h2>
      <p>인턴 및 채용 제안은 아래로 편하게 연락 주세요.</p>
      <div class="mail">
        <code id="email">seoyeon0524@naver.com</code>
        <button class="btn main" id="copy" type="button">이메일 복사</button>
      </div>
      <div class="btns">
        <a class="btn sky" href="https://github.com/" target="_blank" rel="noopener">GitHub</a>
        <a class="btn" href="https://www.notion.so/" target="_blank" rel="noopener">노션</a>
        <a class="btn" href="#top">맨 위로</a>
      </div>
    </div>
  </section>
</main>
<footer>© 2026 이서연</footer>
<div class="toast" id="toast" role="status" aria-live="polite"></div>

<div class="modal" id="m1" role="dialog" aria-modal="true" aria-labelledby="t1"><div class="sheet">
  <h3 id="t1">교내 DESIGN학년제</h3><p>수상 · 상금 100만원</p>
  <h4>내가 한 일</h4><p>(프로젝트 주제와 맡은 역할을 입력해 주세요.)</p>
  <h4>결과</h4><ul><li>교내 DESIGN학년제 수상</li><li>상금 100만원</li></ul>
  <button class="btn first" type="button" data-close>닫기</button>
</div></div>
<div class="modal" id="m2" role="dialog" aria-modal="true" aria-labelledby="t2"><div class="sheet">
  <h3 id="t2">영자신문사 편집국장</h3><p>부원 1년 · 편집국장 1년 6개월</p>
  <h4>내가 한 일</h4><ul><li>부원으로 1년간 기사 작성과 제작에 참여</li><li>편집국장으로 1년 6개월간 편집 방향과 일정을 총괄</li></ul>
  <h4>배운 점</h4><p>(구체적인 성과나 발행 횟수를 입력해 주세요.)</p>
  <button class="btn first" type="button" data-close>닫기</button>
</div></div>
<div class="modal" id="m3" role="dialog" aria-modal="true" aria-labelledby="t3"><div class="sheet">
  <h3 id="t3">상장사 재무비율 분석 (예시)</h3><p>실제 프로젝트로 교체해 주세요.</p>
  <h4>내가 한 일</h4><ul><li>공시 자료에서 재무제표 정리</li><li>수익성, 안정성 비율 산출 및 비교</li></ul>
  <h4>결과</h4><p>(수치를 입력해 주세요.)</p>
  <button class="btn first" type="button" data-close>닫기</button>
</div></div>

<script>
(function(){
  var $=function(id){return document.getElementById(id)};
  var toast=$('toast'),tt;
  function say(m){toast.textContent=m;toast.className='toast on';clearTimeout(tt);tt=setTimeout(function(){toast.className='toast'},2200)}

  /* 상세보기: 이벤트 위임 */
  var last=null;
  function openM(id){
    var m=$(id);if(!m)return;
    last=document.activeElement;m.classList.add('open');document.body.style.overflow='hidden';
    var b=m.querySelector('[data-close]');if(b)b.focus();
  }
  function closeM(){
    var any=document.querySelectorAll('.modal.open');
    for(var i=0;i<any.length;i++)any[i].classList.remove('open');
    document.body.style.overflow='';
    if(last&&last.focus)last.focus();
  }
  document.addEventListener('click',function(e){
    var t=e.target;
    var o=t.closest?t.closest('[data-open]'):null;
    if(o){e.preventDefault();openM(o.getAttribute('data-open'));return}
    if(t.closest&&t.closest('[data-close]')){closeM();return}
    if(t.classList&&t.classList.contains('modal'))closeM();
    var td=t.closest?t.closest('[data-todo]'):null;
    if(td){e.preventDefault();say('이력서 PDF 링크를 연결해 주세요')}
  });
  document.addEventListener('keydown',function(e){if(e.key==='Escape')closeM()});

  /* 이메일 복사 */
  $('copy').addEventListener('click',function(){
    var t=$('email').textContent.trim();
    function fb(){
      var a=document.createElement('textarea');a.value=t;a.style.position='fixed';a.style.opacity='0';
      document.body.appendChild(a);a.select();
      var ok=false;try{ok=document.execCommand('copy')}catch(x){}
      document.body.removeChild(a);
      say(ok?'이메일을 복사했어요':'복사하지 못했어요. 주소를 직접 선택해 주세요');
    }
    if(navigator.clipboard&&navigator.clipboard.writeText){
      navigator.clipboard.writeText(t).then(function(){say('이메일을 복사했어요')},fb);
    }else fb();
  });

  /* SVG 작업실 */
  var svg=$('bs'),debt=$('debt'),rl=$('rl'),re=$('re'),tl=$('tl'),te=$('te'),out=$('out'),mo=$('motion');
  function draw(){
    var d=+debt.value,h=160*d/100;
    rl.setAttribute('y',40);rl.setAttribute('height',h);
    re.setAttribute('y',40+h);re.setAttribute('height',160-h);
    tl.setAttribute('y',40+h/2+4);te.setAttribute('y',40+h+(160-h)/2+4);
    tl.textContent=d>=15?'부채 '+d+'%':'';
    te.textContent=100-d>=15?'자본 '+(100-d)+'%':'';
    out.textContent='부채 '+d+'% · 자본 '+(100-d)+'% · 합계 100%';
  }
  debt.addEventListener('input',draw);
  var pals=document.querySelectorAll('[data-pal]');
  function setPal(p){
    svg.setAttribute('class',(mo.checked?'motion-on ':'')+'pal-'+p);
    for(var i=0;i<pals.length;i++)pals[i].setAttribute('aria-pressed',pals[i].getAttribute('data-pal')===p);
    svg.setAttribute('data-p',p);
  }
  for(var i=0;i<pals.length;i++)pals[i].addEventListener('click',function(){setPal(this.getAttribute('data-pal'))});
  var rm=window.matchMedia&&window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  if(rm){mo.disabled=true;$('mh').textContent='기기의 동작 줄이기 설정이 켜져 있어 움직임을 사용할 수 없어요.'}
  mo.addEventListener('change',function(){setPal(svg.getAttribute('data-p')||'pink')});
  $('reset').addEventListener('click',function(){debt.value=50;mo.checked=false;setPal('pink');draw()});
  setPal('pink');draw();
})();
</script>
</body>
</html>
