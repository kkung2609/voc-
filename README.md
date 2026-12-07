# voc-
<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>VOC Intelligence Platform v1</title>
<style>
:root{--blue:#1267b2;--blue2:#0b5aa5;--nav:#102a43;--bg:#f4f7fb;--card:#fff;--line:#dce5ef;--text:#172b4d;--muted:#60758a;--orange:#f28c28;--green:#24966a;--red:#cf3f4f;--shadow:0 6px 20px rgba(21,46,74,.08)}
*{box-sizing:border-box} body{margin:0;background:var(--bg);color:var(--text);font-family:"Segoe UI","Malgun Gothic",Arial,sans-serif} button,input,select,textarea{font:inherit}
.app{display:grid;grid-template-columns:244px minmax(0,1fr);min-height:100vh}.side{background:linear-gradient(180deg,#0d2741,#102f50);color:#fff;padding:22px 16px;position:sticky;top:0;height:100vh}.brand{display:flex;gap:11px;align-items:center;padding:0 8px 24px}.logo{width:38px;height:38px;border-radius:10px;background:linear-gradient(135deg,#3fa7ff,#0b65b5);display:grid;place-items:center;font-weight:800}.brand b{font-size:16px}.brand small{display:block;color:#a9c2da;margin-top:3px}.nav{display:grid;gap:7px}.nav button{background:transparent;color:#bfd0e1;border:0;text-align:left;padding:12px 14px;border-radius:9px;cursor:pointer}.nav button:hover,.nav button.active{background:#1769aa;color:#fff}.nav .ico{display:inline-block;width:25px}.side-foot{position:absolute;bottom:20px;left:22px;color:#88a5bd;font-size:12px}
.main{min-width:0}.topbar{height:70px;background:#fff;border-bottom:1px solid var(--line);display:flex;align-items:center;justify-content:space-between;padding:0 28px}.topbar h1{font-size:21px;margin:0}.top-actions{display:flex;align-items:center;gap:10px}.pill{padding:7px 10px;border-radius:999px;background:#eaf4ff;color:var(--blue);font-size:12px;font-weight:700}.user{width:34px;height:34px;border-radius:50%;background:#dcecff;display:grid;place-items:center;color:var(--blue);font-weight:800}
.content{padding:24px 28px 36px}.page{display:none}.page.active{display:block}.page-head{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:18px}.page-head h2{margin:0 0 5px;font-size:25px}.page-head p{margin:0;color:var(--muted);font-size:13px}.btn{border:1px solid var(--line);background:#fff;color:var(--text);padding:9px 13px;border-radius:8px;cursor:pointer}.btn.primary{background:var(--blue);color:#fff;border-color:var(--blue)}.btn.danger{color:var(--red)}
.kpis{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:14px;margin-bottom:16px}.card{background:var(--card);border:1px solid #e8eef5;border-radius:12px;box-shadow:var(--shadow);padding:17px}.kpi .label{font-size:12px;color:var(--muted)}.kpi .value{font-size:30px;font-weight:800;margin:7px 0 4px}.trend{font-size:12px}.up{color:var(--red)}.down{color:var(--green)}
.grid-2{display:grid;grid-template-columns:1.55fr 1fr;gap:16px;margin-bottom:16px}.grid-3{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}.card h3{margin:0 0 14px;font-size:15px}.bar-chart{height:215px;display:flex;align-items:flex-end;gap:18px;padding:18px 8px 0;border-bottom:1px solid var(--line)}.bar-col{flex:1;text-align:center;color:var(--muted);font-size:11px}.bar{width:100%;border-radius:7px 7px 0 0;background:linear-gradient(180deg,#52a8ef,#1368b5);margin-bottom:7px;min-height:6px}.donut-wrap{display:flex;align-items:center;justify-content:center;gap:20px;height:220px}.donut{width:150px;height:150px;border-radius:50%;background:conic-gradient(#146cbd 0 51%,#e9782f 51% 69%,#35a777 69% 86%,#a6b4c3 86%);position:relative}.donut:after{content:"1,978";position:absolute;inset:30px;background:#fff;border-radius:50%;display:grid;place-items:center;font-weight:800;font-size:22px}.legend{display:grid;gap:9px;font-size:12px}.dot{display:inline-block;width:9px;height:9px;border-radius:50%;margin-right:7px}.insights{display:grid;gap:10px}.insight{border-left:4px solid var(--blue);background:#f3f8fd;padding:11px 12px;border-radius:6px;font-size:13px}.insight b{display:block;margin-bottom:3px}
.filters{display:flex;gap:9px;flex-wrap:wrap;margin-bottom:12px}.filters input,.filters select{border:1px solid var(--line);background:#fff;border-radius:8px;padding:9px 10px}.filters input{min-width:240px}.table-wrap{overflow:auto;background:#fff;border:1px solid var(--line);border-radius:12px;box-shadow:var(--shadow)}table{width:100%;border-collapse:collapse;font-size:12px;min-width:900px}th{position:sticky;top:0;background:#edf5fc;color:#365472;padding:11px 10px;text-align:left;border-bottom:1px solid var(--line)}td{padding:11px 10px;border-bottom:1px solid #edf1f5;vertical-align:top}tbody tr:hover{background:#f8fbfe}.tag{display:inline-flex;padding:4px 8px;border-radius:999px;background:#eaf4ff;color:#1769aa;margin:2px;font-size:11px}.tag.orange{background:#fff0df;color:#a85c12}.tag.green{background:#e5f6ef;color:#187453}.status{font-weight:700}.status.review{color:var(--orange)}.status.done{color:var(--green)}
.toolbar{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px}.count{color:var(--muted);font-size:13px}.edit-input{width:100%;border:1px solid var(--line);border-radius:6px;padding:6px}.mini-btn{border:0;background:#eaf4ff;color:var(--blue);border-radius:6px;padding:5px 8px;cursor:pointer}.mini-btn.del{background:#fdecef;color:var(--red)}
.rule-tabs{display:flex;gap:8px;margin-bottom:14px;flex-wrap:wrap}.rule-tabs button{border:1px solid var(--line);padding:8px 12px;border-radius:8px;background:#fff;cursor:pointer}.rule-tabs button.active{background:var(--blue);color:#fff}.rule-grid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:14px}.rule-card{background:#fff;border:1px solid var(--line);border-radius:11px;padding:15px}.rule-card h4{margin:0 0 9px}.rule-code{color:var(--blue);font-size:11px;font-weight:700}.rule-card p{font-size:12px;color:var(--muted);line-height:1.55}.rule-meta{display:flex;justify-content:space-between;font-size:11px;border-top:1px solid var(--line);padding-top:10px}.modal{position:fixed;inset:0;background:rgba(9,24,40,.45);display:none;align-items:center;justify-content:center;padding:20px}.modal.open{display:flex}.modal-box{background:#fff;border-radius:13px;width:min(560px,100%);box-shadow:0 20px 60px rgba(0,0,0,.25);padding:20px}.modal-box h3{margin-top:0}.form-grid{display:grid;gap:11px}.form-grid input,.form-grid textarea,.form-grid select{width:100%;border:1px solid var(--line);border-radius:7px;padding:9px}.modal-actions{display:flex;justify-content:flex-end;gap:8px;margin-top:14px}.empty{padding:40px;text-align:center;color:var(--muted)}
@media(max-width:1050px){.kpis{grid-template-columns:repeat(2,1fr)}.grid-2,.grid-3,.rule-grid{grid-template-columns:1fr}.app{grid-template-columns:82px 1fr}.brand div:not(.logo),.nav .txt,.side-foot{display:none}.side{padding:18px 10px}.nav button{text-align:center}.nav .ico{width:auto}.content{padding:18px}}
@media(max-width:620px){.app{display:block}.side{position:static;height:auto}.brand{padding-bottom:10px}.nav{grid-template-columns:repeat(4,1fr)}.topbar{padding:0 14px}.content{padding:14px}.kpis{grid-template-columns:1fr}.page-head{gap:10px}.top-actions .pill{display:none}}
</style>
</head>
<body>
<div class="app">
<aside class="side">
  <div class="brand"><div class="logo">V</div><div><b>VOC Intelligence</b><small>Platform v1.0</small></div></div>
  <nav class="nav">
    <button class="active" data-page="dashboard"><span class="ico">▦</span><span class="txt">Dashboard</span></button>
    <button data-page="vocdb"><span class="ico">▤</span><span class="txt">VOC DB</span></button>
    <button data-page="tags"><span class="ico">⌑</span><span class="txt">Tag 관리</span></button>
    <button data-page="rules"><span class="ico">▣</span><span class="txt">Rule Book</span></button>
  <button data-page="queue"><span class="ico">⚠</span><span class="txt">검토 Queue</span></button><button data-page="reports"><span class="ico">📄</span><span class="txt">보고서 생성</span></button><button data-page="assistant"><span class="ico">🤖</span><span class="txt">AI Assistant</span></button></nav>
  <div class="side-foot">Rule Book 기반 VOC 분석</div>
</aside>
<div class="main">
<header class="topbar"><h1 id="topTitle">Dashboard</h1><div class="top-actions"><span class="pill">데이터 기준 2026.11</span><div class="user">CX</div></div></header>
<main class="content">
<section id="dashboard" class="page active">
  <div class="page-head"><div><h2>VOC 경영 대시보드</h2><p>정리된 VOC DB를 기반으로 서비스·제품·제안 현황을 한눈에 확인합니다.</p></div><button class="btn primary" id="refreshBtn">데이터 새로고침</button></div>
  <div class="kpis">
    <div class="card kpi"><div class="label">전체 VOC</div><div class="value">1,978</div><div class="trend up">▲ 33.5% vs. 9~10월</div></div>
    <div class="card kpi"><div class="label">서비스 불만</div><div class="value">632</div><div class="trend">31.9%</div></div>
    <div class="card kpi"><div class="label">제품 불만</div><div class="value">487</div><div class="trend">24.6%</div></div>
    <div class="card kpi"><div class="label">고객 제안</div><div class="value">215</div><div class="trend down">▲ 개선과제 12건 도출</div></div>
    <div class="card kpi"><div class="label">검토 대상</div><div class="value">194</div><div class="trend down">▼ 기준 보완 전 262건</div></div>
  </div>
  <div class="grid-2">
    <div class="card"><h3>월별 VOC 추이</h3><div class="bar-chart"><div class="bar-col"><div class="bar" style="height:37%"></div>9월<br><b>401</b></div><div class="bar-col"><div class="bar" style="height:100%"></div>10월<br><b>1,081</b></div><div class="bar-col"><div class="bar" style="height:46%"></div>11월<br><b>496</b></div></div></div>
    <div class="card"><h3>VOC 구성</h3><div class="donut-wrap"><div class="donut"></div><div class="legend"><div><span class="dot" style="background:#146cbd"></span>불만 51%</div><div><span class="dot" style="background:#e9782f"></span>칭찬 18%</div><div><span class="dot" style="background:#35a777"></span>제안 17%</div><div><span class="dot" style="background:#a6b4c3"></span>문의 14%</div></div></div></div>
  </div>
  <div class="grid-3">
    <div class="card"><h3>서비스 품질 TOP 5</h3><table><tbody><tr><td>방문시간 지연</td><td><b>132</b></td></tr><tr><td>설명 부족</td><td><b>86</b></td></tr><tr><td>사전연락 미흡</td><td><b>61</b></td></tr><tr><td>불친절</td><td><b>26</b></td></tr><tr><td>과다청구</td><td><b>23</b></td></tr></tbody></table></div>
    <div class="card"><h3>제품 품질 TOP 5</h3><table><tbody><tr><td>가스보일러</td><td><b>154</b></td></tr><tr><td>온수매트</td><td><b>82</b></td></tr><tr><td>가스레인지</td><td><b>71</b></td></tr><tr><td>기름보일러</td><td><b>56</b></td></tr><tr><td>각방제어기</td><td><b>38</b></td></tr></tbody></table></div>
    <div class="card"><h3>AI 핵심 인사이트</h3><div class="insights"><div class="insight"><b>방문 일정 관리</b>지연 VOC 중 사전연락 미흡 태그가 반복 동반됩니다.</div><div class="insight"><b>고객 제안</b>접수채널과 휴일서비스 개선 요청이 상위권입니다.</div><div class="insight"><b>불친절 검토</b>구체 언행이 없는 평가어 단독 건은 사용자 검토가 필요합니다.</div></div></div>
  </div>
</section>
<section id="vocdb" class="page">
  <div class="page-head"><div><h2>정리된 VOC DB</h2><p>태그·분류·등급·검토 상태가 반영된 AI 분석 결과를 조회하고 수정합니다.</p></div><button class="btn" id="exportBtn">CSV 내보내기</button></div>
  <div class="filters"><input id="searchVoc" placeholder="VOC 내용 또는 태그 검색"/><select id="filterView"><option value="">전체 관점</option><option>불만</option><option>칭찬</option><option>제안</option><option>문의</option></select><select id="filterArea"><option value="">전체 영역</option><option>엔지니어</option><option>제품</option><option>정책</option><option>콜센터</option></select><select id="filterReview"><option value="">전체 상태</option><option value="검토완료">검토완료</option><option value="검토필요">검토필요</option></select></div>
  <div class="table-wrap"><table><thead><tr><th>No</th><th>VOC 요약</th><th>관점</th><th>영역</th><th>주유형</th><th>태그</th><th>추천등급</th><th>상태</th><th>수정</th></tr></thead><tbody id="vocRows"></tbody></table></div>
</section>
<section id="tags" class="page">
  <div class="page-head"><div><h2>Tag 관리</h2><p>AI가 VOC마다 붙이는 태그의 정의, 조건, 사용 여부를 직접 관리합니다.</p></div><button class="btn primary" id="addTagBtn">+ Tag 추가</button></div>
  <div class="toolbar"><div class="count" id="tagCount"></div><input id="tagSearch" class="edit-input" style="max-width:260px" placeholder="태그 검색"/></div>
  <div class="table-wrap"><table><thead><tr><th>태그 코드</th><th>태그명</th><th>정의</th><th>분류</th><th>사용건수</th><th>상태</th><th>관리</th></tr></thead><tbody id="tagRows"></tbody></table></div>
</section>
<section id="rules" class="page">
  <div class="page-head"><div><h2>Rule Book 관리</h2><p><File>9~11월 VOC 결과 관리 데이터.xlsx</File>의 Gate2_RuleBook_V3를 기준으로 운영 Rule을 관리합니다.</p></div><button class="btn primary" id="addRuleBtn">+ Rule 추가</button></div>
  <div class="rule-tabs" id="ruleTabs"><button class="active" data-type="gate">Gate2 Rule</button><button data-type="unkind">불친절 VOC</button><button data-type="service">서비스 분석</button><button data-type="product">제품 분석</button></div>
  <div class="rule-grid" id="ruleGrid"></div>
</section>

<section id="queue" class="page"><div class="page-head"><div><h2>검토 Queue</h2><p>사용자 판단 필요 VOC 관리</p></div></div><div class="grid-3"><div class="card"><h3>P1 즉시 검토</h3><ul><li>경고 후보</li><li>안전 이슈</li></ul></div><div class="card"><h3>P2 분류 검토</h3><ul><li>신규 유형</li><li>기준 없음</li></ul></div><div class="card"><h3>P3 등급 미판정</h3><ul><li>증빙 부족</li><li>고객 주장만 존재</li></ul></div></div></section>
<section id="reports" class="page"><div class="page-head"><div><h2>보고서 생성</h2><p>서비스 품질 · 제품 품질 · 정책/제도</p></div></div><div class="grid-3"><div class="card"><h3>서비스 품질</h3><p>대리점<br>콜센터<br>직영센터</p></div><div class="card"><h3>제품 품질</h3><p>가스보일러<br>가스레인지<br>온수매트<br>기름보일러<br>각방제어기</p></div><div class="card"><h3>정책·제도</h3><p>보증기간<br>환불절차</p></div></div></section>
<section id="assistant" class="page"><div class="page-head"><div><h2>AI Assistant</h2><p>VOC Q&A</p></div></div><div class="card"><p>예시 질문</p><div class="tag">최근 증가한 VOC는?</div><div class="tag">불친절 VOC 기준은?</div><div class="tag">대리점 주요 VOC는?</div><div class="insight"><b>답변 예시</b> 방문시간 지연, 설명 부족, 사전연락 미흡이 증가 추세입니다.</div></div></section>
</main>
</div>
</div>
<div class="modal" id="modal"><div class="modal-box"><h3 id="modalTitle">편집</h3><div class="form-grid" id="modalFields"></div><div class="modal-actions"><button class="btn" id="cancelModal">취소</button><button class="btn primary" id="saveModal">저장</button></div></div></div>
<script>
const vocs=[
{id:7,summary:'15시 방문 예정이나 기사 연락 없이 지연됨',view:'불만',area:'엔지니어',type:'방문시간 지연',tags:['확정시간초과','사전연락미흡'],grade:'권고',status:'검토완료'},
{id:110,summary:'예약된 방문 시간에 연락이 없어 방문 여부 확인 요청',view:'불만',area:'엔지니어',type:'방문시간 지연',tags:['고객주장','시간정보부족'],grade:'미판정',status:'검토필요'},
{id:241,summary:'주말에도 서비스 접수가 가능했으면 좋겠음',view:'제안',area:'정책',type:'휴일서비스 확대',tags:['고객제안','서비스시간'],grade:'해당없음',status:'검토완료'},
{id:356,summary:'제품 누수가 재발하고 반복 방문에도 해결되지 않음',view:'불만',area:'제품',type:'반복고장',tags:['가스보일러','누수','재방문'],grade:'검토',status:'검토필요'},
{id:487,summary:'상담 연결이 어렵고 상위 담당자 연결이 거절됨',view:'불만',area:'콜센터',type:'연결지연',tags:['상위연결거절','접근성'],grade:'권고',status:'검토완료'}];
let tags=[
{code:'TAG-SVC-DELAY',name:'방문시간지연',desc:'확정 약속시간 기준 30분 초과',group:'서비스',count:132,active:true},
{code:'TAG-SVC-NOCONTACT',name:'사전연락미흡',desc:'방문 또는 지연 전 사전 연락 없음',group:'서비스',count:61,active:true},
{code:'TAG-SVC-EXPLAIN',name:'설명부족',desc:'원인·수리내용·비용 설명이 부족함',group:'서비스',count:86,active:true},
{code:'TAG-SVC-UNKIND',name:'불친절',desc:'구체적인 반말·고성·무시·일방 종료 등',group:'서비스',count:26,active:true},
{code:'TAG-PROD-REPEAT',name:'반복고장',desc:'동일 또는 유사 증상이 반복 발생',group:'제품',count:42,active:true},
{code:'TAG-PROP-HOLIDAY',name:'휴일서비스',desc:'주말·공휴일·야간 서비스 확대 요청',group:'제안',count:20,active:true}];
const rules={
gate:[{code:'S-01',title:'고객제안',desc:'제품·서비스·정책 개선 제안은 평가대상으로 포함하고 고객제안 카테고리로 집계',mode:'AI 분류 + 승인',status:'운영 확정'},{code:'S-02',title:'관할센터 VOC',desc:'관할센터 처리·응대·운영 관련 VOC를 별도 카테고리로 평가·집계',mode:'AI 분류 + 승인',status:'운영 확정'},{code:'S-03',title:'중복접수',desc:'동일 고객·동일 이슈·유사 기간의 대표건 1건을 유지',mode:'Rule + 유사도',status:'추가 확인'},{code:'S-04',title:'Call유형 오등록',desc:'등록 유형과 실제 상담 내용이 다르면 재분류 후 재평가',mode:'AI 추천 + 승인',status:'기준 개선'}],
unkind:[{code:'UK-01',title:'구체 불친절 언행',desc:'반말·고성·짜증·비꼼·무시·일방 종료 등 구체 행동이 있으면 불친절 확정',mode:'AI 탐지 + 승인',status:'확정'},{code:'UK-02',title:'평가어 단독',desc:'“불친절함”, “태도 별로”만 존재하면 자동 확정하지 않고 검토로 전환',mode:'사용자 검토',status:'확정'},{code:'UK-03',title:'객관 사건 동반',desc:'지연·과다청구 등 객관 사건을 주유형으로, 불친절은 보조태그로 처리',mode:'Rule + AI',status:'확정'},{code:'UK-05',title:'분류와 등급 분리',desc:'불친절 유형은 유지하되 증빙이 부족하면 등급만 미판정',mode:'AI 추천 + 승인',status:'확정'}],
service:[{code:'T-01',title:'서비스 직원 불친절',desc:'무성의·질문 무시·짜증·불쾌한 언행을 기준으로 권고·주의·경고 후보 추천',mode:'AI + Rule',status:'확정'},{code:'T-02',title:'수리 관련 설명 부족',desc:'고장원인·수리내용·비용·사용법의 설명 누락 여부 판단',mode:'AI + 승인',status:'확정'},{code:'T-13',title:'방문시간 지연',desc:'확정 약속시간 기준 30분 초과 시 평가적용',mode:'Rule',status:'확정'}],
product:[{code:'P-01',title:'제품 품질',desc:'고장·누수·소음·내구성·반복고장 등 제품 자체 문제 분류',mode:'AI 분류',status:'초안'},{code:'P-02',title:'제품 기능',desc:'성능·편의·사용성·디자인 관련 만족·불만·제안 분류',mode:'AI 분류',status:'초안'},{code:'P-03',title:'고객 요구',desc:'수리·교환·환불·기능추가·가격개선 등 요구 태그 생성',mode:'AI 태깅',status:'보완 필요'}]};
let currentRuleType='gate'; let modalState={type:null,index:null};
const $=s=>document.querySelector(s), $$=s=>document.querySelectorAll(s);
function renderVocs(){const q=$('#searchVoc').value.toLowerCase(),v=$('#filterView').value,a=$('#filterArea').value,r=$('#filterReview').value;const filtered=vocs.filter(x=>(!q||(x.summary+' '+x.tags.join(' ')).toLowerCase().includes(q))&&(!v||x.view===v)&&(!a||x.area===a)&&(!r||x.status===r));$('#vocRows').innerHTML=filtered.map(x=>`<tr><td>${x.id}</td><td>${x.summary}</td><td>${x.view}</td><td>${x.area}</td><td>${x.type}</td><td>${x.tags.map(t=>`<span class="tag">${t}</span>`).join('')}</td><td>${x.grade}</td><td class="status ${x.status==='검토필요'?'review':'done'}">${x.status}</td><td><button class="mini-btn" onclick="editVoc(${x.id})">편집</button></td></tr>`).join('')||'<tr><td colspan="9" class="empty">조건에 맞는 VOC가 없습니다.</td></tr>'}
function renderTags(){const q=$('#tagSearch').value.toLowerCase();const list=tags.filter(x=>(x.name+x.code+x.desc).toLowerCase().includes(q));$('#tagCount').textContent=`총 ${list.length}개 태그`;$('#tagRows').innerHTML=list.map((x,i)=>`<tr><td>${x.code}</td><td><b>${x.name}</b></td><td>${x.desc}</td><td>${x.group}</td><td>${x.count}</td><td>${x.active?'사용':'중지'}</td><td><button class="mini-btn" onclick="editTag(${tags.indexOf(x)})">수정</button> <button class="mini-btn del" onclick="deleteTag(${tags.indexOf(x)})">삭제</button></td></tr>`).join('')}
function renderRules(){const list=rules[currentRuleType];$('#ruleGrid').innerHTML=list.map((x,i)=>`<div class="rule-card"><div class="rule-code">${x.code}</div><h4>${x.title}</h4><p>${x.desc}</p><div class="rule-meta"><span>${x.mode}</span><b>${x.status}</b></div><div style="margin-top:10px"><button class="mini-btn" onclick="editRule(${i})">수정</button></div></div>`).join('')}
function openModal(title,fields,onSave){$('#modalTitle').textContent=title;$('#modalFields').innerHTML=fields.map(f=>`<label>${f.label}<${f.kind||'input'} data-key="${f.key}" ${f.kind==='textarea'?'rows="3"':''}>${f.kind==='textarea'?(f.value||''):''}</${f.kind||'input'}></label>`).join('').replace(/<input([^>]*)>(.*?)<\/input>/g,(m,a,b)=>`<input${a} value="${b}">`);$('#modal').classList.add('open');$('#saveModal').onclick=()=>{const data={};$$('#modalFields [data-key]').forEach(el=>data[el.dataset.key]=el.value);onSave(data);$('#modal').classList.remove('open')}}
window.editVoc=id=>{const x=vocs.find(v=>v.id===id);openModal('VOC 분석결과 수정',[{label:'VOC 요약',key:'summary',kind:'textarea',value:x.summary},{label:'주유형',key:'type',value:x.type},{label:'태그(쉼표 구분)',key:'tags',value:x.tags.join(',')},{label:'추천등급',key:'grade',value:x.grade},{label:'검토상태',key:'status',value:x.status}],d=>{Object.assign(x,d,{tags:d.tags.split(',').map(s=>s.trim()).filter(Boolean)});renderVocs()})};
window.editTag=i=>{const x=tags[i];openModal('Tag 수정',[{label:'태그 코드',key:'code',value:x.code},{label:'태그명',key:'name',value:x.name},{label:'정의',key:'desc',kind:'textarea',value:x.desc},{label:'분류',key:'group',value:x.group}],d=>{Object.assign(x,d);renderTags()})};
window.deleteTag=i=>{if(confirm('이 태그를 삭제하시겠습니까?')){tags.splice(i,1);renderTags()}};
window.editRule=i=>{const x=rules[currentRuleType][i];openModal('Rule 수정',[{label:'Rule 코드',key:'code',value:x.code},{label:'Rule 명',key:'title',value:x.title},{label:'판단 기준',key:'desc',kind:'textarea',value:x.desc},{label:'자동화 방식',key:'mode',value:x.mode},{label:'상태',key:'status',value:x.status}],d=>{Object.assign(x,d);renderRules()})};
$$('.nav button').forEach(b=>b.onclick=()=>{$$('.nav button').forEach(x=>x.classList.remove('active'));b.classList.add('active');$$('.page').forEach(x=>x.classList.remove('active'));$('#'+b.dataset.page).classList.add('active');$('#topTitle').textContent=b.querySelector('.txt').textContent});
['searchVoc','filterView','filterArea','filterReview'].forEach(id=>$('#'+id).addEventListener('input',renderVocs));$('#tagSearch').addEventListener('input',renderTags);
$('#addTagBtn').onclick=()=>openModal('Tag 추가',[{label:'태그 코드',key:'code',value:'TAG-'},{label:'태그명',key:'name',value:''},{label:'정의',key:'desc',kind:'textarea',value:''},{label:'분류',key:'group',value:'서비스'}],d=>{tags.push({...d,count:0,active:true});renderTags()});
$('#addRuleBtn').onclick=()=>openModal('Rule 추가',[{label:'Rule 코드',key:'code',value:''},{label:'Rule 명',key:'title',value:''},{label:'판단 기준',key:'desc',kind:'textarea',value:''},{label:'자동화 방식',key:'mode',value:'AI + 승인'},{label:'상태',key:'status',value:'초안'}],d=>{rules[currentRuleType].push(d);renderRules()});
$$('#ruleTabs button').forEach(b=>b.onclick=()=>{$$('#ruleTabs button').forEach(x=>x.classList.remove('active'));b.classList.add('active');currentRuleType=b.dataset.type;renderRules()});
$('#cancelModal').onclick=()=>$('#modal').classList.remove('open');$('#modal').onclick=e=>{if(e.target.id==='modal')$('#modal').classList.remove('open')};
$('#refreshBtn').onclick=()=>{const b=$('#refreshBtn');b.textContent='새로고침 완료 ✓';setTimeout(()=>b.textContent='데이터 새로고침',1400)};
$('#exportBtn').onclick=()=>{const headers=['No','VOC요약','관점','영역','주유형','태그','추천등급','상태'];const rows=vocs.map(x=>[x.id,x.summary,x.view,x.area,x.type,x.tags.join('|'),x.grade,x.status]);const csv='\ufeff'+[headers,...rows].map(r=>r.map(v=>'"'+String(v).replaceAll('"','""')+'"').join(',')).join('\n');const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([csv],{type:'text/csv'}));a.download='VOC_DB_샘플.csv';a.click();URL.revokeObjectURL(a.href)};
renderVocs();renderTags();renderRules();
</script>
</body></html>
