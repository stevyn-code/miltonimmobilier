<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Milton Immobilier — Social Platform</title>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0;}
:root{
  --brand:#1D9E75;--brand-light:#E1F5EE;--brand-dark:#085041;
  --text-1:#1a1a1a;--text-2:#555;--text-3:#888;
  --bg:#f5f6f8;--surface:#fff;
  --border:rgba(0,0,0,0.08);--border-md:rgba(0,0,0,0.14);
  --r:10px;--r-lg:14px;--shadow:0 1px 4px rgba(0,0,0,0.07);
}
body{font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:var(--bg);color:var(--text-1);font-size:14px;line-height:1.5;-webkit-tap-highlight-color:transparent;}

/* LAYOUT */
.app{display:flex;min-height:100vh;}
.sidebar{width:224px;background:var(--surface);border-right:1px solid var(--border);display:flex;flex-direction:column;position:fixed;top:0;left:0;height:100vh;z-index:300;overflow-y:auto;transition:transform .25s cubic-bezier(.4,0,.2,1);}
.main{margin-left:224px;flex:1;min-width:0;}
.sidebar-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,.4);z-index:299;}
.sidebar-overlay.visible{display:block;}

/* SIDEBAR */
.logo-zone{padding:16px 14px 12px;border-bottom:1px solid var(--border);}
.logo-row{display:flex;align-items:center;gap:10px;}
.logo-icon{width:32px;height:32px;background:var(--brand);border-radius:8px;display:flex;align-items:center;justify-content:center;flex-shrink:0;}
.logo-icon svg{width:17px;height:17px;fill:#fff;}
.logo-name{font-size:13px;font-weight:600;line-height:1.2;}
.logo-sub{font-size:11px;color:var(--text-3);}
nav{padding:8px 6px;flex:1;}
.nav-sec{font-size:10px;font-weight:600;text-transform:uppercase;letter-spacing:.8px;color:var(--text-3);padding:10px 8px 4px;}
.nav-item{display:flex;align-items:center;gap:8px;padding:9px 10px;border-radius:var(--r);cursor:pointer;font-size:13px;color:var(--text-2);margin-bottom:1px;transition:background .12s;user-select:none;}
.nav-item:hover{background:var(--bg);color:var(--text-1);}
.nav-item.active{background:var(--brand-light);color:var(--brand-dark);font-weight:500;}
.nav-item svg{width:15px;height:15px;flex-shrink:0;opacity:.7;}
.sidebar-foot{padding:10px 12px;border-top:1px solid var(--border);}
.save-chip{font-size:11px;text-align:center;padding:5px 10px;border-radius:8px;background:var(--brand-light);color:var(--brand-dark);font-weight:500;}

/* TOPBAR */
.topbar{background:var(--surface);border-bottom:1px solid var(--border);padding:12px 20px;display:flex;align-items:center;justify-content:space-between;position:sticky;top:0;z-index:100;gap:8px;}
.topbar-left{min-width:0;flex:1;}
.t1{font-size:15px;font-weight:600;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.t2{font-size:11px;color:var(--text-3);margin-top:1px;}
.topbar-right{display:flex;gap:6px;align-items:center;flex-shrink:0;}
.hamburger{display:none;width:36px;height:36px;border-radius:var(--r);border:1px solid var(--border-md);background:var(--surface);cursor:pointer;align-items:center;justify-content:center;flex-shrink:0;}
.hamburger svg{width:18px;height:18px;}

/* BUTTONS */
.btn{display:inline-flex;align-items:center;gap:5px;padding:7px 13px;border-radius:var(--r);font-size:12px;font-weight:500;cursor:pointer;border:1px solid var(--border-md);background:var(--surface);color:var(--text-1);transition:background .12s;white-space:nowrap;user-select:none;}
.btn:hover{background:var(--bg);}
.btn:active{transform:scale(.97);}
.btn.primary{background:var(--brand);color:#fff;border-color:var(--brand);}
.btn.primary:hover{background:var(--brand-dark);}
.btn.danger{background:#FCEBEB;color:#501313;border-color:#f09595;}
.btn.sm{padding:4px 10px;font-size:11px;}

/* CONTENT */
.content{padding:18px 20px;}
.view{display:none;}
.view.active{display:block;}
.card{background:var(--surface);border:1px solid var(--border);border-radius:var(--r-lg);padding:16px 18px;margin-bottom:14px;box-shadow:var(--shadow);}
.card-hd{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px;gap:8px;}
.card-title{font-size:14px;font-weight:600;}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:14px;}
.g4{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;}

/* KPIs */
.kpi-card{background:var(--bg);border-radius:var(--r);padding:12px 13px;position:relative;}
.kpi-platform{display:flex;align-items:center;gap:5px;font-size:11px;color:var(--text-3);margin-bottom:6px;}
.dot{width:8px;height:8px;border-radius:50%;flex-shrink:0;}
.kpi-val{font-size:20px;font-weight:700;line-height:1;}
.kpi-lbl{font-size:11px;color:var(--text-3);margin-top:2px;}
.delta{display:inline-block;font-size:11px;font-weight:500;padding:2px 7px;border-radius:10px;margin-top:4px;}
.up{background:#E1F5EE;color:#085041;}
.dn{background:#FCEBEB;color:#501313;}
.kpi-edit-btn{position:absolute;top:7px;right:7px;width:20px;height:20px;border-radius:5px;border:1px solid var(--border);background:var(--surface);cursor:pointer;display:flex;align-items:center;justify-content:center;opacity:0;transition:opacity .15s;font-size:11px;}
.kpi-card:hover .kpi-edit-btn{opacity:1;}

/* TABLES */
.tbl{width:100%;border-collapse:collapse;font-size:13px;}
.tbl th{text-align:left;padding:7px 10px;color:var(--text-3);font-weight:500;font-size:11px;text-transform:uppercase;letter-spacing:.4px;border-bottom:1px solid var(--border);}
.tbl td{padding:9px 10px;border-bottom:1px solid var(--border);vertical-align:middle;}
.tbl tr:last-child td{border-bottom:none;}
.tbl tr:hover td{background:var(--bg);}
.platform-row{display:flex;align-items:center;gap:6px;font-weight:500;}
.bar-wrap{background:var(--border);border-radius:4px;height:5px;width:70px;overflow:hidden;}
.bar-fill{height:100%;border-radius:4px;background:var(--brand);}
.eng-hi{background:#E1F5EE;color:#085041;padding:2px 8px;border-radius:8px;font-size:11px;font-weight:600;}
.eng-md{background:#FAEEDA;color:#412402;padding:2px 8px;border-radius:8px;font-size:11px;font-weight:600;}
.eng-lo{background:#F1EFE8;color:#2C2C2A;padding:2px 8px;border-radius:8px;font-size:11px;font-weight:600;}

/* MONTH TABS */
.month-tabs-bar{display:flex;background:var(--surface);border:1px solid var(--border);border-radius:var(--r-lg);overflow-x:auto;overflow-y:hidden;margin-bottom:16px;box-shadow:var(--shadow);scrollbar-width:none;}
.month-tabs-bar::-webkit-scrollbar{display:none;}
.month-tab{flex-shrink:0;flex:1;min-width:70px;padding:11px 8px;text-align:center;cursor:pointer;color:var(--text-3);border-right:1px solid var(--border);transition:all .15s;position:relative;overflow:hidden;user-select:none;}
.month-tab:last-child{border-right:none;}
.month-tab:hover{background:var(--bg);color:var(--text-1);}
.month-tab.active{color:#fff;font-weight:600;}
.tab-month{font-size:14px;font-weight:700;display:block;}
.tab-sub{font-size:10px;opacity:.8;display:block;margin-top:1px;}
.tab-bar{position:absolute;bottom:0;left:0;height:3px;transition:width .3s;}

/* PLAN HEADER */
.plan-header-card{background:var(--surface);border:1px solid var(--border);border-radius:var(--r-lg);padding:16px 18px;margin-bottom:14px;box-shadow:var(--shadow);}
.plan-month-title{font-size:18px;font-weight:700;outline:none;display:inline-block;}
.plan-month-title:focus{background:var(--bg);border-radius:6px;padding:1px 6px;}
.plan-goal-input{font-size:13px;color:var(--text-2);border:1px dashed var(--border);border-radius:6px;padding:5px 9px;background:transparent;width:100%;margin-top:6px;outline:none;}
.plan-goal-input:focus{border-color:var(--brand);background:var(--bg);}
.prog-bar-wrap{background:var(--border);height:6px;border-radius:4px;overflow:hidden;margin-top:10px;}
.prog-bar-fill{height:100%;border-radius:4px;transition:width .4s;}

/* AXES */
.axes-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:8px;}
.axe-item{display:flex;gap:8px;align-items:flex-start;padding:9px 10px;background:var(--bg);border-radius:var(--r);}
.axe-dot{width:8px;height:8px;border-radius:50%;background:var(--brand);margin-top:5px;flex-shrink:0;}
.axe-txt{font-size:13px;flex:1;outline:none;line-height:1.4;}
.axe-txt:focus{background:var(--surface);border-radius:5px;padding:1px 4px;}
.del-x{opacity:0;cursor:pointer;font-size:14px;color:var(--text-3);flex-shrink:0;transition:opacity .13s;line-height:1.4;}
.axe-item:hover .del-x{opacity:1;}

/* WEEKS */
.weeks-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:12px;margin-bottom:14px;}
.week-card{background:var(--surface);border:1px solid var(--border);border-radius:var(--r-lg);overflow:hidden;box-shadow:var(--shadow);}
.week-hd{padding:10px 13px 8px;border-bottom:1px solid var(--border);display:flex;align-items:center;gap:8px;}
.week-badge{font-size:12px;font-weight:600;background:var(--brand);color:#fff;padding:3px 10px;border-radius:12px;outline:none;white-space:nowrap;flex-shrink:0;cursor:text;}
.week-badge:focus{background:var(--brand-dark);}
.week-dates{font-size:11px;color:var(--text-3);border:none;background:transparent;outline:none;flex:1;min-width:0;}
.week-dates:focus{background:var(--bg);border-radius:5px;padding:2px 5px;}
.week-del{opacity:0;cursor:pointer;font-size:14px;color:var(--text-3);flex-shrink:0;transition:opacity .13s;}
.week-hd:hover .week-del{opacity:1;}
.week-body{padding:6px 10px;}

/* TASKS */
.task-row{display:flex;gap:8px;align-items:flex-start;padding:6px 0;border-bottom:1px solid var(--border);}
.task-row:last-child{border-bottom:none;}
.task-cb{width:17px;height:17px;border:1.5px solid var(--border-md);border-radius:4px;flex-shrink:0;cursor:pointer;display:flex;align-items:center;justify-content:center;transition:all .13s;margin-top:1px;}
.task-cb.done{background:var(--brand);border-color:var(--brand);}
.task-cb.done::after{content:'';display:block;width:4px;height:7px;border:1.5px solid #fff;border-top:none;border-left:none;transform:rotate(45deg) translate(-1px,-1px);}
.task-main{flex:1;min-width:0;cursor:pointer;}
.task-name{font-size:13px;line-height:1.4;}
.task-name.done{text-decoration:line-through;color:var(--text-3);}
.task-tag{display:inline-flex;align-items:center;font-size:10px;padding:2px 7px;border-radius:8px;font-weight:500;white-space:nowrap;cursor:pointer;flex-shrink:0;margin-left:5px;}
.task-platforms{display:flex;gap:3px;flex-wrap:wrap;margin-top:3px;}
.plat-badge{font-size:10px;padding:1px 6px;border-radius:6px;border:1px solid var(--border);color:var(--text-3);background:var(--bg);}
.task-detail-preview{font-size:11px;color:var(--text-3);margin-top:2px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.task-dates-row{font-size:10px;color:var(--text-3);margin-top:3px;display:flex;gap:10px;flex-wrap:wrap;}
.task-del-btn{opacity:0;cursor:pointer;font-size:14px;color:var(--text-3);transition:opacity .13s;line-height:1;padding:2px;flex-shrink:0;}
.task-row:hover .task-del-btn{opacity:1;}
.add-task-row{display:flex;gap:6px;padding:8px 0 2px;align-items:center;}
.add-task-input{flex:1;border:1px solid var(--border);border-radius:var(--r);padding:5px 9px;font-size:12px;background:var(--bg);outline:none;min-width:0;}
.add-task-input:focus{border-color:var(--brand);}
.tag-sel{border:1px solid var(--border);border-radius:var(--r);padding:4px 5px;font-size:11px;background:var(--bg);outline:none;max-width:100px;}

/* TASK DETAIL MODAL */
.task-detail-section{margin-bottom:14px;}
.task-detail-label{font-size:11px;font-weight:600;color:var(--text-3);text-transform:uppercase;letter-spacing:.5px;margin-bottom:5px;}
.detail-textarea{width:100%;border:1px solid var(--border-md);border-radius:var(--r);padding:8px 10px;font-size:13px;outline:none;background:var(--bg);resize:vertical;min-height:80px;line-height:1.5;font-family:inherit;}
.detail-textarea:focus{border-color:var(--brand);}
.plat-toggles{display:flex;flex-wrap:wrap;gap:6px;}
.plat-toggle{padding:5px 12px;border-radius:20px;border:1.5px solid var(--border-md);font-size:12px;cursor:pointer;transition:all .13s;user-select:none;}
.plat-toggle.on{font-weight:600;}
.tag-list{display:flex;flex-wrap:wrap;gap:6px;}
.tag-option{padding:5px 12px;border-radius:20px;border:1.5px solid var(--border-md);font-size:12px;cursor:pointer;transition:all .13s;user-select:none;}
.tag-option.sel{font-weight:600;}
.date-row{display:grid;grid-template-columns:1fr 1fr;gap:10px;}
.date-field label{font-size:11px;color:var(--text-3);display:block;margin-bottom:4px;}
.date-field input{width:100%;border:1px solid var(--border-md);border-radius:var(--r);padding:6px 9px;font-size:13px;outline:none;background:var(--bg);}
.date-field input:focus{border-color:var(--brand);}
.section-divider{height:1px;background:var(--border);margin:14px 0;}

/* CALENDAR */
.cal-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:4px;}
.cal-header-cell{text-align:center;font-size:11px;font-weight:600;color:var(--text-3);padding:4px 0;text-transform:uppercase;}
.cal-day{min-height:80px;border:1px solid var(--border);border-radius:var(--r);padding:4px;background:var(--surface);position:relative;}
.cal-day.today{border-color:var(--brand);background:var(--brand-light);}
.cal-day.other-month{background:var(--bg);opacity:.5;}
.cal-day-num{font-size:11px;font-weight:600;color:var(--text-3);margin-bottom:3px;}
.cal-day.today .cal-day-num{color:var(--brand-dark);}
.cal-task-chip{font-size:10px;padding:2px 5px;border-radius:5px;margin-bottom:2px;cursor:pointer;line-height:1.3;overflow:hidden;white-space:nowrap;text-overflow:ellipsis;display:block;}
.cal-task-chip.done{text-decoration:line-through;opacity:.5;}
.cal-nav{display:flex;align-items:center;justify-content:space-between;margin-bottom:12px;}
.cal-nav-title{font-size:15px;font-weight:600;}

/* COMPETITORS */
.comp-card{background:var(--surface);border:1px solid var(--border);border-radius:var(--r-lg);padding:14px 16px;margin-bottom:10px;box-shadow:var(--shadow);position:relative;}
.comp-card.is-milton{border-color:var(--brand);border-width:2px;}
.comp-name{font-size:14px;font-weight:600;outline:none;display:inline-block;}
.comp-name:focus{background:var(--bg);border-radius:5px;padding:1px 5px;}
.comp-stats-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:8px;margin-top:10px;}
.comp-stat{background:var(--bg);border-radius:8px;padding:8px 6px;text-align:center;}
.comp-stat-val{font-size:14px;font-weight:700;outline:none;}
.comp-stat-val:focus{background:var(--surface);border-radius:4px;padding:0 3px;}
.comp-stat-lbl{font-size:10px;color:var(--text-3);margin-top:1px;}
.comp-position-badge{font-size:11px;padding:3px 10px;border-radius:12px;font-weight:500;}
.pos-1{background:#FAEEDA;color:#412402;}
.pos-2{background:#E1F5EE;color:#085041;}
.pos-3{background:#E6F1FB;color:#042C53;}
.pos-other{background:#F1EFE8;color:#444;}
.comp-del{position:absolute;top:10px;right:10px;opacity:0;cursor:pointer;font-size:15px;color:var(--text-3);}
.comp-card:hover .comp-del{opacity:1;}
.comp-notes{font-size:12px;color:var(--text-2);margin-top:8px;outline:none;border:1px dashed transparent;border-radius:5px;padding:2px 4px;width:100%;display:block;}
.comp-notes:hover{border-color:var(--border-md);}
.comp-notes:focus{border-color:var(--brand);background:var(--bg);}

/* SETTINGS LABELS */
.label-item{display:flex;align-items:center;gap:8px;padding:8px 10px;background:var(--bg);border-radius:var(--r);margin-bottom:6px;}
.label-color-dot{width:14px;height:14px;border-radius:50%;flex-shrink:0;cursor:pointer;}
.label-name-input{flex:1;border:none;background:transparent;outline:none;font-size:13px;font-weight:500;}
.label-name-input:focus{background:var(--surface);border-radius:5px;padding:1px 5px;}

/* ADS */
.ads-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:14px;}
.ad-stat-row{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;margin-top:8px;}
.ad-stat{text-align:center;background:var(--bg);border-radius:7px;padding:7px 4px;}
.ad-stat-val{font-size:14px;font-weight:600;outline:none;}
.ad-stat-lbl{font-size:10px;color:var(--text-3);margin-top:1px;}

/* REVIEWS */
.review-item{padding:12px;background:var(--bg);border-radius:var(--r);margin-bottom:8px;position:relative;}
.review-hd{display:flex;align-items:center;justify-content:space-between;margin-bottom:4px;}
.review-name{font-size:13px;font-weight:500;outline:none;}
.review-date{font-size:11px;color:var(--text-3);outline:none;}
.review-stars{color:#EF9F27;font-size:13px;margin-bottom:3px;}
.review-txt{font-size:12px;color:var(--text-2);line-height:1.5;outline:none;}
.review-replied{display:inline-block;font-size:10px;background:#E1F5EE;color:#085041;padding:2px 7px;border-radius:6px;margin-top:4px;}
.review-del{position:absolute;top:10px;right:10px;opacity:0;cursor:pointer;font-size:15px;color:var(--text-3);}
.review-item:hover .review-del{opacity:1;}

/* MODAL */
.modal-overlay{position:fixed;inset:0;background:rgba(0,0,0,.4);z-index:500;display:flex;align-items:flex-end;justify-content:center;}
.modal-overlay.hidden{display:none;}
.modal{background:var(--surface);border-radius:18px 18px 0 0;padding:20px;width:100%;max-width:520px;max-height:90vh;overflow-y:auto;box-shadow:0 -4px 24px rgba(0,0,0,.15);}
.modal-handle{width:36px;height:4px;background:var(--border-md);border-radius:4px;margin:0 auto 16px;}
.modal-title{font-size:15px;font-weight:600;margin-bottom:14px;}
.modal-field{margin-bottom:12px;}
.modal-field label{display:block;font-size:12px;font-weight:500;color:var(--text-2);margin-bottom:4px;}
.modal-field input,.modal-field select,.modal-field textarea{width:100%;border:1px solid var(--border-md);border-radius:var(--r);padding:8px 10px;font-size:13px;outline:none;background:var(--bg);font-family:inherit;}
.modal-field input:focus,.modal-field select:focus,.modal-field textarea:focus{border-color:var(--brand);}
.modal-actions{display:flex;gap:8px;justify-content:flex-end;margin-top:16px;}

/* TIMELINE */
.tl-row{display:flex;align-items:stretch;border-bottom:1px solid var(--border);}
.tl-row:last-child{border-bottom:none;}
.tl-label{width:80px;flex-shrink:0;padding:12px 8px;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;gap:2px;}
.tl-content{flex:1;padding:10px 14px;display:flex;flex-direction:column;gap:5px;min-width:0;}
.tl-goal{font-size:12px;color:var(--text-2);font-style:italic;}
.tl-chips{display:flex;flex-wrap:wrap;gap:4px;}
.tl-chip{font-size:11px;padding:2px 8px;border-radius:10px;border:1px solid var(--border);background:var(--bg);color:var(--text-2);cursor:pointer;}
.tl-chip.done{text-decoration:line-through;opacity:.45;}
.tl-prog-bar{height:4px;background:var(--border);border-radius:4px;overflow:hidden;margin-top:3px;}
.tl-prog-fill{height:100%;border-radius:4px;transition:width .4s;}

/* NOTIF */
.notif{position:fixed;bottom:24px;left:50%;transform:translateX(-50%);background:var(--brand-dark);color:#fff;padding:9px 18px;border-radius:20px;font-size:13px;z-index:999;transition:opacity .3s;opacity:0;pointer-events:none;white-space:nowrap;}
.notif.show{opacity:1;}

[contenteditable]{outline:none;}
[contenteditable]:hover{background:rgba(29,158,117,.06);border-radius:4px;}
[contenteditable]:focus{background:var(--bg);border-radius:5px;padding:1px 4px;}

/* ===== RESPONSIVE ===== */
@media(max-width:1024px){
  .g4{grid-template-columns:repeat(2,1fr);}
  .weeks-grid{grid-template-columns:1fr;}
  .ads-grid{grid-template-columns:1fr;}
}
@media(max-width:768px){
  .sidebar{transform:translateX(-224px);}
  .sidebar.open{transform:translateX(0);box-shadow:4px 0 20px rgba(0,0,0,.15);}
  .main{margin-left:0;}
  .hamburger{display:flex;}
  .g2{grid-template-columns:1fr;}
  .g4{grid-template-columns:repeat(2,1fr);}
  .weeks-grid,.ads-grid,.axes-grid{grid-template-columns:1fr;}
  .content{padding:12px;}
  .topbar{padding:10px 12px;}
  .card{padding:12px 13px;margin-bottom:10px;}
  .comp-stats-grid{grid-template-columns:repeat(2,1fr);}
  .cal-day{min-height:56px;}
  .cal-grid{gap:2px;}
  .tbl{font-size:12px;}
  .tbl th,.tbl td{padding:6px 7px;}
  .month-tabs-bar{border-radius:var(--r);}
  .kpi-val{font-size:18px;}
  .t1{font-size:14px;}
}
@media(max-width:480px){
  .g4{grid-template-columns:repeat(2,1fr);}
  .cal-day{min-height:44px;padding:3px;}
  .cal-task-chip{font-size:9px;}
  .cal-day-num{font-size:10px;}
  .date-row{grid-template-columns:1fr;}
  .comp-stats-grid{grid-template-columns:repeat(2,1fr);}
  .modal{padding:16px 14px;}
  .kpi-val{font-size:16px;}
}
</style>
</head>
<body>

<div class="notif" id="notif">Sauvegardé ✓</div>
<div class="modal-overlay hidden" id="modal-overlay"><div class="modal" id="modal-body"></div></div>
<div class="sidebar-overlay" id="sidebar-overlay" onclick="closeSidebar()"></div>

<div class="app">
<aside class="sidebar" id="sidebar">
    <div class="logo-zone">
    <div class="logo-row">
      <div class="logo-icon"><svg viewBox="0 0 24 24"><path d="M3 9l9-7 9 7v11a2 2 0 01-2 2H5a2 2 0 01-2-2z"/><polyline points="9 22 9 12 15 12 15 22" style="fill:none;stroke:#fff;stroke-width:1.5"/></svg></div>
      <div><div class="logo-name">Milton Immobilier</div><div class="logo-sub">Social Platform</div></div>
    </div>
  </div>
  <nav>
    <div class="nav-sec">Tableau de bord</div>
    <div class="nav-item active" data-view="dashboard"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/><rect x="14" y="14" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/></svg>Vue d'ensemble</div>
    <div class="nav-item" data-view="performance"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/></svg>Performances</div>
    <div class="nav-item" data-view="plan"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>Plans d'action</div>
    <div class="nav-item" data-view="calendar"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/><circle cx="8" cy="16" r="1" fill="currentColor"/><circle cx="12" cy="16" r="1" fill="currentColor"/><circle cx="16" cy="16" r="1" fill="currentColor"/></svg>Calendrier</div>
    <div class="nav-item" data-view="timeline"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><line x1="3" y1="12" x2="21" y2="12"/><circle cx="7" cy="12" r="2"/><circle cx="12" cy="12" r="2"/><circle cx="17" cy="12" r="2"/></svg>Vue globale</div>
    <div class="nav-sec" style="margin-top:4px;">Canaux</div>
    <div class="nav-item" data-view="ads"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M12 2L2 7l10 5 10-5-10-5z"/><path d="M2 17l10 5 10-5"/><path d="M2 12l10 5 10-5"/></svg>Publicités</div>
    <div class="nav-item" data-view="concurrents"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87"/><path d="M16 3.13a4 4 0 010 7.75"/></svg>Concurrents</div>
    <div class="nav-item" data-view="avis"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg>Avis clients</div>
    <div class="nav-item" data-view="settings"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"><circle cx="12" cy="12" r="3"/><path d="M19.4 15a1.65 1.65 0 00.33 1.82l.06.06a2 2 0 010 2.83 2 2 0 01-2.83 0l-.06-.06a1.65 1.65 0 00-1.82-.33 1.65 1.65 0 00-1 1.51V21a2 2 0 01-2 2 2 2 0 01-2-2v-.09A1.65 1.65 0 009 19.4a1.65 1.65 0 00-1.82.33l-.06.06a2 2 0 01-2.83-2.83l.06-.06A1.65 1.65 0 004.68 15a1.65 1.65 0 00-1.51-1H3a2 2 0 01-2-2 2 2 0 012-2h.09A1.65 1.65 0 004.6 9a1.65 1.65 0 00-.33-1.82l-.06-.06a2 2 0 012.83-2.83l.06.06A1.65 1.65 0 009 4.68a1.65 1.65 0 001-1.51V3a2 2 0 012-2 2 2 0 012 2v.09a1.65 1.65 0 001 1.51 1.65 1.65 0 001.82-.33l.06-.06a2 2 0 012.83 2.83l-.06.06A1.65 1.65 0 0019.4 9a1.65 1.65 0 001.51 1H21a2 2 0 012 2 2 2 0 01-2 2h-.09a1.65 1.65 0 00-1.51 1z"/></svg>Paramètres</div>
  </nav>
  <div class="sidebar-foot"><div class="save-chip" id="save-status">Chargement...</div></div>
</aside>

<main class="main">

<!-- DASHBOARD -->
<div id="view-dashboard" class="view active">
  <div class="topbar">
    <div class="hamburger" onclick="openSidebar()"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg></div>
    <div class="topbar-left"><div class="t1">Vue d'ensemble</div><div class="t2">Cliquez sur n'importe quelle valeur pour modifier</div></div>
    <div class="topbar-right"><button class="btn primary sm" onclick="openAddKpi()">+ KPI</button></div>
  </div>
  <div class="content">
    <div class="card"><div class="card-hd"><span class="card-title">Abonnés par plateforme</span></div><div class="g4" id="kpi-grid"></div></div>
    <div class="g2">
      <div class="card"><div class="card-hd"><span class="card-title">Top publications</span><button class="btn sm" onclick="openAddPost()">+</button></div><div style="overflow-x:auto;"><table class="tbl"><thead><tr><th>Publication</th><th>Impr.</th><th>Inter.</th><th></th></tr></thead><tbody id="posts-tbody"></tbody></table></div></div>
      <div class="card"><div class="card-hd"><span class="card-title">Recommandations</span><button class="btn sm" onclick="addRec()">+</button></div><div id="recs-list"></div></div>
    </div>
  </div>
</div>

<!-- PERFORMANCE -->
<div id="view-performance" class="view">
  <div class="topbar">
    <div class="hamburger" onclick="openSidebar()"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg></div>
    <div class="topbar-left"><div class="t1">Performances</div></div>
    <div class="topbar-right"><button class="btn sm" onclick="openAddPlatform()">+ Réseau</button></div>
  </div>
  <div class="content">
    <div class="card"><div class="card-hd"><span class="card-title">Performances par réseau</span></div><div style="overflow-x:auto;"><table class="tbl"><thead><tr><th>Plateforme</th><th>Abonnés</th><th>Évol.</th><th>Impressions</th><th>Interactions</th><th>Pubs</th><th>Portée</th><th></th></tr></thead><tbody id="perf-tbody"></tbody></table></div></div>
    <div class="g2">
      <div class="card"><div class="card-hd"><span class="card-title">Top Reels Instagram</span><button class="btn sm" onclick="openAddReel()">+</button></div><table class="tbl"><thead><tr><th>Reel</th><th>Vues</th><th>Eng.</th><th></th></tr></thead><tbody id="reels-tbody"></tbody></table></div>
      <div class="card"><div class="card-hd"><span class="card-title">Démographie Instagram</span></div>
        <div class="g2" style="margin-bottom:10px;">
          <div style="background:var(--bg);border-radius:var(--r);padding:10px;text-align:center;"><div style="font-size:18px;font-weight:700;color:var(--brand-dark);" contenteditable id="dem-femme">53,3%</div><div style="font-size:11px;color:var(--text-3);">Femmes</div></div>
          <div style="background:var(--bg);border-radius:var(--r);padding:10px;text-align:center;"><div style="font-size:18px;font-weight:700;color:#042C53;" contenteditable id="dem-homme">27,5%</div><div style="font-size:11px;color:var(--text-3);">Hommes</div></div>
        </div>
        <div style="font-size:11px;color:var(--text-3);font-weight:600;margin-bottom:4px;">Top villes</div>
        <div style="font-size:12px;color:var(--text-2);line-height:1.8;" contenteditable id="dem-villes">Cayenne 31,9% · Montjoly 13,1% · Macouria 7,1% · Matoury 6,5%</div>
      </div>
    </div>
  </div>
</div>

<!-- PLANS D'ACTION -->
<div id="view-plan" class="view">
  <div class="topbar">
    <div class="hamburger" onclick="openSidebar()"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg></div>
    <div class="topbar-left"><div class="t1">Plans d'action</div><div class="t2">Cliquez sur une tâche pour voir le détail</div></div>
    <div class="topbar-right"><button class="btn sm" onclick="openAddMonth()">+ Mois</button><button class="btn primary sm" onclick="openAddWeek()">+ Semaine</button></div>
  </div>
  <div class="content"><div class="month-tabs-bar" id="month-tabs"></div><div id="plan-content"></div></div>
</div>

<!-- CALENDRIER -->
<div id="view-calendar" class="view">
  <div class="topbar">
    <div class="hamburger" onclick="openSidebar()"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg></div>
    <div class="topbar-left"><div class="t1">Calendrier éditorial</div></div>
  </div>
  <div class="content">
    <div class="card">
      <div class="cal-nav"><button class="btn sm" onclick="calPrev()">← Précédent</button><span class="cal-nav-title" id="cal-title"></span><button class="btn sm" onclick="calNext()">Suivant →</button></div>
      <div class="cal-grid" id="cal-header"></div>
      <div class="cal-grid" id="cal-body" style="margin-top:4px;"></div>
    </div>
    <div class="card"><div class="card-hd"><span class="card-title">Tâches sans date de publication</span></div><div id="cal-unscheduled"></div></div>
  </div>
</div>

<!-- VUE GLOBALE -->
<div id="view-timeline" class="view">
  <div class="topbar">
    <div class="hamburger" onclick="openSidebar()"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg></div>
    <div class="topbar-left"><div class="t1">Vue globale</div></div>
  </div>
  <div class="content"><div class="card"><div class="card-hd"><span class="card-title">Avancement par mois</span></div><div id="timeline-grid"></div></div></div>
</div>

<!-- ADS -->
<div id="view-ads" class="view">
  <div class="topbar">
    <div class="hamburger" onclick="openSidebar()"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg></div>
    <div class="topbar-left"><div class="t1">Publicités</div></div>
    <div class="topbar-right"><button class="btn primary sm" onclick="openAddAd()">+ Campagne</button></div>
  </div>
  <div class="content"><div class="ads-grid" id="ads-grid"></div><div class="card" style="margin-top:14px;"><div class="card-hd"><span class="card-title">Récapitulatif</span></div><div class="g4" id="ads-summary"></div></div></div>
</div>

<!-- CONCURRENTS -->
<div id="view-concurrents" class="view">
  <div class="topbar">
    <div class="hamburger" onclick="openSidebar()"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg></div>
    <div class="topbar-left"><div class="t1">Concurrents</div><div class="t2">Classé par engagement · Cliquez pour modifier</div></div>
    <div class="topbar-right"><button class="btn primary sm" onclick="openAddCompetitor()">+ Concurrent</button></div>
  </div>
  <div class="content">
    <div class="card"><div class="card-hd"><span class="card-title">Facebook</span></div><div id="comp-fb-list"></div></div>
    <div class="card"><div class="card-hd"><span class="card-title">Instagram</span></div><div id="comp-ig-list"></div></div>
  </div>
</div>

<!-- AVIS -->
<div id="view-avis" class="view">
  <div class="topbar">
    <div class="hamburger" onclick="openSidebar()"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg></div>
    <div class="topbar-left"><div class="t1">Avis Google</div></div>
    <div class="topbar-right"><button class="btn primary sm" onclick="openAddReview()">+ Avis</button></div>
  </div>
  <div class="content">
    <div class="g4" style="margin-bottom:14px;">
      <div style="background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:12px;text-align:center;"><div style="font-size:24px;font-weight:700;color:#EF9F27;" contenteditable id="note-moy">4,75</div><div style="font-size:11px;color:var(--text-3);">Note /5</div></div>
      <div style="background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:12px;text-align:center;"><div style="font-size:24px;font-weight:700;" id="nb-avis-display">5</div><div style="font-size:11px;color:var(--text-3);">Avis</div></div>
      <div style="background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:12px;text-align:center;"><div style="font-size:24px;font-weight:700;" contenteditable id="portee-google">2 389</div><div style="font-size:11px;color:var(--text-3);">Portée</div></div>
      <div style="background:var(--surface);border:1px solid var(--border);border-radius:var(--r);padding:12px;text-align:center;"><div style="font-size:24px;font-weight:700;" contenteditable id="clics-fiche">367</div><div style="font-size:11px;color:var(--text-3);">Clics</div></div>
    </div>
    <div class="card"><div class="card-hd"><span class="card-title">Avis reçus</span></div><div id="reviews-list"></div></div>
  </div>
</div>

<!-- PARAMÈTRES -->
<div id="view-settings" class="view">
  <div class="topbar">
    <div class="hamburger" onclick="openSidebar()"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="18" x2="21" y2="18"/></svg></div>
    <div class="topbar-left"><div class="t1">Paramètres</div></div>
  </div>
  <div class="content">
    <div class="card"><div class="card-hd"><span class="card-title">Étiquettes de tâches</span><button class="btn sm primary" onclick="addLabel()">+ Étiquette</button></div><div id="labels-list"></div></div>
    <div class="card"><div class="card-hd"><span class="card-title">Plateformes de publication</span><button class="btn sm primary" onclick="addPlatformLabel()">+ Plateforme</button></div><div id="platforms-list"></div></div>
    <div class="card"><div class="card-hd"><span class="card-title">Données</span></div><div style="display:flex;gap:8px;flex-wrap:wrap;"><button class="btn" onclick="if(confirm('Réinitialiser toutes les données ?')){localStorage.removeItem('milton_v4');location.reload();}">Réinitialiser</button><button class="btn" onclick="exportData()">Exporter JSON</button></div></div>
  </div>
</div>

</main>
</div>

<script>
const DEFAULTS={
  labels:[
    {id:'boost',name:'Boost payant',color:'#EF9F27'},
    {id:'video-pro',name:'Vidéo pro',color:'#E1306C'},
    {id:'video-rapide',name:'Vidéo rapide',color:'#7F77DD'},
    {id:'carrousel',name:'Carrousel',color:'#0A66C2'},
    {id:'pub-simple',name:'Publication simple',color:'#1D9E75'},
    {id:'story',name:'Story',color:'#FF6B35'},
  ],
  platforms:[
    {id:'instagram',name:'Instagram',color:'#E1306C'},
    {id:'facebook',name:'Facebook',color:'#1877F2'},
    {id:'tiktok',name:'TikTok',color:'#010101'},
    {id:'linkedin',name:'LinkedIn',color:'#0A66C2'},
    {id:'youtube',name:'YouTube',color:'#FF0000'},
    {id:'google',name:'Google Business',color:'#4285F4'},
  ],
  kpis:[
    {id:1,platform:'Facebook',color:'#1877F2',subscribers:'3 250',label:'abonnés',delta:'+6,73%',up:true},
    {id:2,platform:'Instagram',color:'#E1306C',subscribers:'4 974',label:'abonnés',delta:'+4,43%',up:true},
    {id:3,platform:'TikTok',color:'#010101',subscribers:'8 390',label:'abonnés',delta:'+3,35%',up:true},
    {id:4,platform:'LinkedIn',color:'#0A66C2',subscribers:'740',label:'abonnés',delta:'+0,82%',up:true},
  ],
  posts:[
    {id:1,title:'À LOUER – Rémire-Montjoly 957€',sub:'3 mars · TikTok',impr:'34,8K',inter:'2 139'},
    {id:2,title:'Maison T5 – Âmes-Claires 598 500€',sub:'9 mars · Facebook',impr:'19,1K',inter:'270'},
    {id:3,title:'À VENDRE – Matoury 395 000€',sub:'6 mars · TikTok',impr:'13,0K',inter:'548'},
  ],
  recs:[
    {id:1,text:'Augmenter la régularité — 3 posts/semaine min.'},
    {id:2,text:'Booster les exclusivités — Budget 20€ par vidéo.'},
    {id:3,text:'Stories interactives — Sondages et Q&A.'},
    {id:4,text:'Contenu humain — Présenter les collaborateurs.'},
  ],
  platforms_perf:[
    {id:1,name:'Facebook',color:'#1877F2',subs:'3 250',delta:'+6,73%',up:true,impr:'134 110',inter:'732',pubs:'26',perf:86},
    {id:2,name:'Instagram',color:'#E1306C',subs:'4 974',delta:'+4,43%',up:true,impr:'111 870',inter:'2 359',pubs:'39',perf:72},
    {id:3,name:'TikTok',color:'#010101',subs:'8 390',delta:'+3,35%',up:true,impr:'138 280',inter:'4 358',pubs:'12',perf:65},
    {id:4,name:'LinkedIn',color:'#0A66C2',subs:'740',delta:'+0,82%',up:true,impr:'897',inter:'128',pubs:'2',perf:30},
  ],
  reels:[
    {id:1,title:'Maison T5 Âmes-Claires',views:'16,5K',eng:'7,93',engClass:'hi'},
    {id:2,title:'À VENDRE – Cayenne 436K€',views:'4 014',eng:'7,35',engClass:'hi'},
    {id:3,title:'À LOUER – Rémire 957€',views:'11,3K',eng:'5,82',engClass:'md'},
  ],
  currentMonth:'avril',
  months:[
    {id:'avril',label:'Avril',year:'2026',color:'#1D9E75',goal:'Augmenter le nombre d\'abonnés sur tous les réseaux',
      improvements:['Augmenter le volume de publications','Contenus interactifs (sondages, Q&A)','Mettre en avant le côté humain','Valoriser l\'expertise immobilière'],
      weeks:[
        {id:'s1',num:'Semaine 1',dates:'31 mars – 6 avril',tasks:[
          {id:101,text:'Booster vidéos biens exclusivité',labelId:'boost',platforms:['instagram','facebook','tiktok'],detail:'Budget 20€ par vidéo. Cibler Rémire-Montjoly et Matoury en priorité.',dateEchange:'2026-03-28',datePublication:'2026-04-01',done:false},
          {id:102,text:'Stories interactives avec sondages',labelId:'story',platforms:['instagram','facebook'],detail:'Sondage : Achat ou location ? + Question ouverte sur les critères.',dateEchange:'2026-03-29',datePublication:'2026-04-02',done:false},
          {id:103,text:'Définir charte graphique',labelId:'pub-simple',platforms:['instagram','facebook'],detail:'Couleurs, typos, format des visuels. Présenter à Johan pour validation.',dateEchange:'2026-03-30',datePublication:'',done:false},
          {id:104,text:'Contenu expertise : conseils estimation',labelId:'carrousel',platforms:['instagram','linkedin'],detail:'Carrousel : 5 critères pour bien estimer son bien.',dateEchange:'2026-04-01',datePublication:'2026-04-03',done:false},
          {id:105,text:'Vidéo spontanée équipe (TikTok)',labelId:'video-rapide',platforms:['tiktok','instagram'],detail:'Format fun & humain. Idée : une journée chez Milton.',dateEchange:'2026-04-02',datePublication:'2026-04-04',done:false},
        ]},
        {id:'s2',num:'Semaine 2',dates:'7 – 13 avril',tasks:[
          {id:201,text:'Booster vidéo bien exclusif',labelId:'boost',platforms:['instagram','facebook','tiktok'],detail:'Budget 20€. Sélectionner le bien avec le meilleur potentiel.',dateEchange:'2026-04-05',datePublication:'2026-04-07',done:false},
          {id:202,text:'Carrousel avant/après (potentiel IA)',labelId:'carrousel',platforms:['instagram','facebook'],detail:'Montrer un bien avec travaux + simulation IA de la rénovation.',dateEchange:'2026-04-06',datePublication:'2026-04-09',done:false},
          {id:203,text:'Vidéo spontanée commerciaux',labelId:'video-rapide',platforms:['tiktok','instagram'],detail:'Format à définir en équipe. Rester spontané et authentique.',dateEchange:'2026-04-08',datePublication:'2026-04-10',done:false},
        ]},
        {id:'s3',num:'Semaine 3',dates:'14 – 20 avril',tasks:[
          {id:301,text:'Booster vidéo bien exclusif',labelId:'boost',platforms:['instagram','facebook','tiktok'],detail:'Budget 20€. Choisir le bien le plus engageant visuellement.',dateEchange:'2026-04-12',datePublication:'2026-04-14',done:false},
          {id:302,text:'Pourquoi déléguer sa gestion locative ?',labelId:'pub-simple',platforms:['facebook','linkedin','instagram'],detail:'Publication argumentée : 5 raisons clés. Ton expert et rassurant.',dateEchange:'2026-04-13',datePublication:'2026-04-16',done:false},
          {id:303,text:'Q&A vidéo — 3 questions clients',labelId:'video-rapide',platforms:['instagram','tiktok'],detail:'3 questions de clients. Réponses courtes et directes.',dateEchange:'2026-04-14',datePublication:'2026-04-17',done:false},
        ]},
        {id:'s4',num:'Semaine 4',dates:'21 – 27 avril',tasks:[
          {id:401,text:'Calendrier éditorial mai',labelId:'pub-simple',platforms:['instagram','facebook','tiktok','linkedin'],detail:'Préparer le planning complet du mois de mai.',dateEchange:'2026-04-21',datePublication:'',done:false},
          {id:402,text:'Portrait collaborateur du mois',labelId:'video-pro',platforms:['instagram','facebook','linkedin'],detail:'Nom, poste, parcours, ce que j\'aime chez Milton.',dateEchange:'2026-04-22',datePublication:'2026-04-24',done:false},
          {id:403,text:'Vidéo bien exceptionnel : drone + intérieur',labelId:'video-pro',platforms:['instagram','facebook','tiktok','youtube'],detail:'Production pro. Drone extérieur + visite intérieure + voix off.',dateEchange:'2026-04-23',datePublication:'2026-04-26',done:false},
        ]},
      ],
    },
    {id:'mai',label:'Mai',year:'2026',color:'#0A66C2',goal:'Consolider la communauté et renforcer l\'image premium',
      improvements:['Lancer série portraits collaborateurs','Guides pratiques immobilier','Augmenter fréquence Reels Instagram','Activer LinkedIn avec contenu pro'],
      weeks:[
        {id:'s1',num:'Semaine 1',dates:'28 avril – 4 mai',tasks:[
          {id:501,text:'Booster vidéo bien exclusif',labelId:'boost',platforms:['instagram','facebook','tiktok'],detail:'Budget 20€.',dateEchange:'2026-04-26',datePublication:'2026-04-28',done:false},
          {id:502,text:'Portrait collaborateur',labelId:'video-pro',platforms:['instagram','facebook','linkedin'],detail:'2ème épisode de la série.',dateEchange:'2026-04-27',datePublication:'2026-04-29',done:false},
        ]},
        {id:'s2',num:'Semaine 2',dates:'5 – 11 mai',tasks:[
          {id:601,text:'Guide : 5 erreurs avant d\'acheter',labelId:'carrousel',platforms:['instagram','facebook','linkedin'],detail:'Format carrousel éducatif. Ton conseil expert.',dateEchange:'2026-05-03',datePublication:'2026-05-06',done:false},
          {id:602,text:'Story : sondage achat/location',labelId:'story',platforms:['instagram','facebook'],detail:'Sondage simple avec résultats partagés en story suivante.',dateEchange:'2026-05-04',datePublication:'2026-05-07',done:false},
        ]},
      ],
    },
    {id:'juin',label:'Juin',year:'2026',color:'#E1306C',goal:'Maximiser la visibilité estivale et les prises de contact',
      improvements:['Campagnes publicitaires estivales','Contenus biens en location','Solliciter des avis Google','Renforcer Google Business'],
      weeks:[
        {id:'s1',num:'Semaine 1',dates:'26 mai – 1er juin',tasks:[
          {id:701,text:'Campagne Meta Ads estivale',labelId:'boost',platforms:['instagram','facebook'],detail:'Budget 30€. Cibler les biens en location pour l\'été.',dateEchange:'2026-05-24',datePublication:'2026-05-26',done:false},
        ]},
      ],
    },
    {id:'juillet',label:'Juillet',year:'2026',color:'#EF9F27',goal:'Maintenir l\'activité estivale et préparer la rentrée',
      improvements:['Planifier posts juillet/août à l\'avance','Contenus evergreen (guides)','Biens pour la rentrée scolaire','Stratégie contenu automne'],
      weeks:[
        {id:'s1',num:'Semaine 1',dates:'30 juin – 6 juillet',tasks:[
          {id:801,text:'Programmer les posts juillet/août',labelId:'pub-simple',platforms:['instagram','facebook','tiktok'],detail:'Planifier et programmer tout le contenu estival à l\'avance.',dateEchange:'2026-06-28',datePublication:'2026-06-30',done:false},
        ]},
      ],
    },
  ],
  ads:[
    {id:1,platform:'Meta Ads',color:'#1877F2',campaign:'Publication "À LOUER – Rémire"',spent:'10,16€',stats:[{v:'17,96K',l:'Impressions'},{v:'1 596',l:'Clics'},{v:'8,89%',l:'CTR'},{v:'0,57€',l:'CPM'},{v:'0,01€',l:'CPC'},{v:'774',l:'Visites'}],note:'CPM très bas = excellent ROI.',noteColor:'#E1F5EE',noteTxt:'#085041'},
    {id:2,platform:'Google Ads',color:'#4285F4',campaign:'Agence Immobilière Guyane · SMART',spent:'120,21€',stats:[{v:'16,45K',l:'Impressions'},{v:'1 683',l:'Clics'},{v:'10,23%',l:'CTR'},{v:'7,31€',l:'CPM'},{v:'0,07€',l:'CPC'},{v:'139',l:'Conversions'}],note:'ROAS 1,16 · 139 conversions.',noteColor:'#E6F1FB',noteTxt:'#042C53'},
  ],
  competitors_fb:[
    {id:1,name:'Cara Immobilier',isMilton:false,subs:'11 350',engagement:'0,05',publications:'13',notes:'Grosse base d\'abonnés mais très faible engagement.',engClass:'lo'},
    {id:2,name:'GESTIMMO',isMilton:false,subs:'9 904',engagement:'0,01',publications:'18',notes:'Nombreuses publications mais quasi aucune interaction.',engClass:'lo'},
    {id:3,name:'KM Immo',isMilton:false,subs:'4 372',engagement:'0,41',publications:'12',notes:'Bon engagement relatif malgré une audience plus faible.',engClass:'md'},
    {id:4,name:'Milton Immobilier',isMilton:true,subs:'3 255',engagement:'1,69',publications:'26',notes:'Meilleur taux d\'engagement de la zone. Contenu vidéo de qualité.',engClass:'hi'},
  ],
  competitors_ig:[
    {id:1,name:'Agence Laforêt Guyane',isMilton:false,subs:'654',engagement:'5,81',reels:'2',publications:'—',notes:'Engagement remarquable avec une petite audience. À surveiller.',engClass:'hi'},
    {id:2,name:'Milton Immobilier',isMilton:true,subs:'4 974',engagement:'5,68',reels:'11',publications:'39',notes:'Très bon engagement sur les Reels. Leader en volume de contenu.',engClass:'hi'},
    {id:3,name:'Km Immo',isMilton:false,subs:'2 026',engagement:'0,15',reels:'12',publications:'5',notes:'Production régulière de Reels mais faible engagement.',engClass:'lo'},
  ],
  reviews:[
    {id:1,name:'Iris FURMANSKI',date:'23 mars 2026',stars:5,text:'L\'accompagnement de M. Milton et M. Bauza a été remarquable.',replied:true},
    {id:2,name:'M. H. (Mo.)',date:'21 mars 2026',stars:4,text:'Bonne agence dont le personnel fera tout pour vous satisfaire.',replied:true},
    {id:3,name:'Seb Pix',date:'4 mars 2026',stars:5,text:'Très satisfait de la prestation, merci à toute l\'équipe !',replied:true},
  ],
  calYear:2026,calMonth:3,
};

let D={};

// ── Shared storage via window.storage API (persists across sessions & users) ──
async function loadShared(){
  try{
    const res = await window.storage.get('milton_social_data', true);
    D = res ? JSON.parse(res.value) : JSON.parse(JSON.stringify(DEFAULTS));
  } catch(e){
    // Fallback: try localStorage then defaults
    try{const s=localStorage.getItem('milton_v4');D=s?JSON.parse(s):JSON.parse(JSON.stringify(DEFAULTS));}
    catch(e2){D=JSON.parse(JSON.stringify(DEFAULTS));}
  }
  renderAll();
}

async function save(){
  collectFields();
  const payload = JSON.stringify(D);
  // Save to shared storage (visible to all users)
  try{ await window.storage.set('milton_social_data', payload, true); }
  catch(e){ /* fallback */ }
  // Also save to localStorage as backup
  try{ localStorage.setItem('milton_v4', payload); }catch(e){}
  showNotif('Sauvegardé ✓');
  document.getElementById('save-status').textContent='Sauvegardé '+new Date().toLocaleTimeString('fr-FR',{hour:'2-digit',minute:'2-digit'});
}

function load(){
  // Try shared storage first (async), render immediately with local/defaults while loading
  try{const s=localStorage.getItem('milton_v4');D=s?JSON.parse(s):JSON.parse(JSON.stringify(DEFAULTS));}
  catch(e){D=JSON.parse(JSON.stringify(DEFAULTS));}
  loadShared(); // async update
}

function autoSave(){clearTimeout(window._t);window._t=setTimeout(save,900);}
const FIELDS=['dem-femme','dem-homme','dem-villes','note-moy','portee-google','clics-fiche'];
function collectFields(){D._fields={};FIELDS.forEach(id=>{const el=document.getElementById(id);if(el)D._fields[id]=el.innerText;});}
function restoreFields(){if(!D._fields)return;FIELDS.forEach(id=>{const el=document.getElementById(id);if(el&&D._fields[id])el.innerText=D._fields[id];});}
function gv(id){return(document.getElementById(id)||{}).value||'';}
function showNotif(msg){const n=document.getElementById('notif');n.textContent=msg;n.classList.add('show');setTimeout(()=>n.classList.remove('show'),2000);}
function openModal(html,cb){document.getElementById('modal-body').innerHTML='<div class="modal-handle"></div>'+html;document.getElementById('modal-overlay').classList.remove('hidden');document.getElementById('modal-overlay').onclick=e=>{if(e.target.id==='modal-overlay')closeModal();};window._mc=cb;}
function closeModal(){document.getElementById('modal-overlay').classList.add('hidden');}
function confirmModal(){if(window._mc)window._mc();closeModal();}
function monthProg(m){const all=m.weeks.reduce((a,w)=>a+w.tasks.length,0);const done=m.weeks.reduce((a,w)=>a+w.tasks.filter(t=>t.done).length,0);return all===0?0:Math.round(done/all*100);}
function getLabel(id){return D.labels.find(l=>l.id===id)||{name:id||'—',color:'#888'};}
function getPlatform(id){return D.platforms.find(p=>p.id===id)||{name:id,color:'#888'};}
function allTasks(){return D.months.flatMap(m=>m.weeks.flatMap(w=>w.tasks));}
function formatDate(d){if(!d)return'';try{const[y,mo,day]=d.split('-');return`${day}/${mo}/${y}`;}catch(e){return d;}}

document.addEventListener('input',e=>{if(e.target.contentEditable==='true')autoSave();});
document.querySelectorAll('.nav-item').forEach(el=>{
  el.addEventListener('click',()=>{
    document.querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
    el.classList.add('active');
    document.querySelectorAll('.view').forEach(v=>v.classList.remove('active'));
    document.getElementById('view-'+el.dataset.view).classList.add('active');
    closeSidebar();
    const v=el.dataset.view;
    if(v==='plan')renderPlan();
    if(v==='calendar')renderCalendar();
    if(v==='timeline')renderTimeline();
    if(v==='settings')renderSettings();
    if(v==='concurrents'){renderCompFb();renderCompIg();}
  });
});
function openSidebar(){document.getElementById('sidebar').classList.add('open');document.getElementById('sidebar-overlay').classList.add('visible');}
function closeSidebar(){document.getElementById('sidebar').classList.remove('open');document.getElementById('sidebar-overlay').classList.remove('visible');}
function renderAll(){renderKpis();renderPosts();renderRecs();renderPlatforms();renderReels();renderPlan();renderCompFb();renderCompIg();renderAds();renderReviews();renderSettings();restoreFields();}

/* KPIs */
function renderKpis(){document.getElementById('kpi-grid').innerHTML=D.kpis.map(k=>`<div class="kpi-card"><button class="kpi-edit-btn" onclick="editKpi(${k.id})">✏</button><div class="kpi-platform"><div class="dot" style="background:${k.color}"></div>${k.platform}</div><div class="kpi-val">${k.subscribers}</div><div class="kpi-lbl">${k.label}</div><span class="delta ${k.up?'up':'dn'}">${k.delta}</span></div>`).join('');}
function openAddKpi(){openModal(`<div class="modal-title">Ajouter un KPI</div><div class="modal-field"><label>Plateforme</label><input id="m-pf"></div><div class="modal-field"><label>Couleur</label><input id="m-col" value="#888888"></div><div class="modal-field"><label>Valeur</label><input id="m-val"></div><div class="modal-field"><label>Label</label><input id="m-lbl" value="abonnés"></div><div class="modal-field"><label>Delta</label><input id="m-delta" placeholder="+0,00%"></div><div class="modal-field"><label>Tendance</label><select id="m-up"><option value="1">↑ Hausse</option><option value="0">↓ Baisse</option></select></div><div class="modal-actions"><button class="btn" onclick="closeModal()">Annuler</button><button class="btn primary" onclick="confirmModal()">Ajouter</button></div>`,()=>{D.kpis.push({id:Date.now(),platform:gv('m-pf'),color:gv('m-col'),subscribers:gv('m-val'),label:gv('m-lbl'),delta:gv('m-delta'),up:gv('m-up')==='1'});renderKpis();save();});}
function editKpi(id){const k=D.kpis.find(x=>x.id===id);openModal(`<div class="modal-title">Modifier ${k.platform}</div><div class="modal-field"><label>Plateforme</label><input id="m-pf" value="${k.platform}"></div><div class="modal-field"><label>Couleur</label><input id="m-col" value="${k.color}"></div><div class="modal-field"><label>Valeur</label><input id="m-val" value="${k.subscribers}"></div><div class="modal-field"><label>Label</label><input id="m-lbl" value="${k.label}"></div><div class="modal-field"><label>Delta</label><input id="m-delta" value="${k.delta}"></div><div class="modal-field"><label>Tendance</label><select id="m-up"><option value="1" ${k.up?'selected':''}>↑ Hausse</option><option value="0" ${!k.up?'selected':''}>↓ Baisse</option></select></div><div class="modal-actions"><button class="btn danger" onclick="D.kpis=D.kpis.filter(x=>x.id!==${id});renderKpis();save();closeModal();">Supprimer</button><button class="btn" onclick="closeModal()">Annuler</button><button class="btn primary" onclick="confirmModal()">OK</button></div>`,()=>{k.platform=gv('m-pf');k.color=gv('m-col');k.subscribers=gv('m-val');k.label=gv('m-lbl');k.delta=gv('m-delta');k.up=gv('m-up')==='1';renderKpis();save();});}

/* POSTS & RECS */
function renderPosts(){document.getElementById('posts-tbody').innerHTML=D.posts.map(p=>`<tr><td><div style="font-weight:500;" contenteditable onblur="updPost(${p.id},'title',this.innerText)">${p.title}</div><div style="font-size:11px;color:var(--text-3);" contenteditable onblur="updPost(${p.id},'sub',this.innerText)">${p.sub}</div></td><td style="font-weight:600;color:var(--brand-dark);" contenteditable onblur="updPost(${p.id},'impr',this.innerText)">${p.impr}</td><td contenteditable onblur="updPost(${p.id},'inter',this.innerText)">${p.inter}</td><td><button class="btn sm danger" onclick="D.posts=D.posts.filter(x=>x.id!==${p.id});renderPosts();save();">✕</button></td></tr>`).join('');}
function updPost(id,f,val){const p=D.posts.find(x=>x.id===id);if(p){p[f]=val;autoSave();}}
function openAddPost(){openModal(`<div class="modal-title">Ajouter une publication</div><div class="modal-field"><label>Titre</label><input id="m-t"></div><div class="modal-field"><label>Date / Plateforme</label><input id="m-s"></div><div class="modal-field"><label>Impressions</label><input id="m-i"></div><div class="modal-field"><label>Interactions</label><input id="m-in"></div><div class="modal-actions"><button class="btn" onclick="closeModal()">Annuler</button><button class="btn primary" onclick="confirmModal()">Ajouter</button></div>`,()=>{D.posts.push({id:Date.now(),title:gv('m-t'),sub:gv('m-s'),impr:gv('m-i'),inter:gv('m-in')});renderPosts();save();});}
function renderRecs(){document.getElementById('recs-list').innerHTML=D.recs.map((r,i)=>`<div style="display:flex;gap:8px;align-items:flex-start;padding:9px;background:var(--bg);border-radius:var(--r);margin-bottom:6px;"><div style="width:20px;height:20px;border-radius:50%;background:var(--brand);color:#fff;font-size:10px;font-weight:700;display:flex;align-items:center;justify-content:center;flex-shrink:0;">${i+1}</div><div style="font-size:13px;flex:1;line-height:1.5;" contenteditable onblur="D.recs[${i}].text=this.innerText;autoSave();">${r.text}</div><span onclick="D.recs.splice(${i},1);renderRecs();save();" style="cursor:pointer;opacity:.4;font-size:14px;">✕</span></div>`).join('');}
function addRec(){D.recs.push({id:Date.now(),text:'Nouvelle recommandation'});renderRecs();save();}

/* PERF & REELS */
function renderPlatforms(){document.getElementById('perf-tbody').innerHTML=D.platforms_perf.map(p=>`<tr><td><div class="platform-row"><div class="dot" style="background:${p.color}"></div><span contenteditable onblur="updPlat(${p.id},'name',this.innerText)">${p.name}</span></div></td><td contenteditable onblur="updPlat(${p.id},'subs',this.innerText)">${p.subs}</td><td><span class="delta ${p.up?'up':'dn'}" contenteditable onblur="updPlat(${p.id},'delta',this.innerText)">${p.delta}</span></td><td contenteditable onblur="updPlat(${p.id},'impr',this.innerText)">${p.impr}</td><td contenteditable onblur="updPlat(${p.id},'inter',this.innerText)">${p.inter}</td><td contenteditable onblur="updPlat(${p.id},'pubs',this.innerText)">${p.pubs}</td><td><div class="bar-wrap"><div class="bar-fill" style="width:${p.perf}%"></div></div></td><td><button class="btn sm danger" onclick="D.platforms_perf=D.platforms_perf.filter(x=>x.id!==${p.id});renderPlatforms();save();">✕</button></td></tr>`).join('');}
function updPlat(id,f,val){const p=D.platforms_perf.find(x=>x.id===id);if(p){p[f]=val;autoSave();}}
function openAddPlatform(){openModal(`<div class="modal-title">Ajouter un réseau</div><div class="modal-field"><label>Nom</label><input id="m-n"></div><div class="modal-field"><label>Couleur</label><input id="m-c" value="#888"></div><div class="modal-field"><label>Abonnés</label><input id="m-s"></div><div class="modal-field"><label>Impressions</label><input id="m-i"></div><div class="modal-field"><label>Interactions</label><input id="m-in"></div><div class="modal-field"><label>Publications</label><input id="m-p"></div><div class="modal-actions"><button class="btn" onclick="closeModal()">Annuler</button><button class="btn primary" onclick="confirmModal()">Ajouter</button></div>`,()=>{D.platforms_perf.push({id:Date.now(),name:gv('m-n'),color:gv('m-c'),subs:gv('m-s'),delta:'+0%',up:true,impr:gv('m-i'),inter:gv('m-in'),pubs:gv('m-p'),perf:50});renderPlatforms();save();});}
function renderReels(){document.getElementById('reels-tbody').innerHTML=D.reels.map(r=>`<tr><td contenteditable onblur="updReel(${r.id},'title',this.innerText)">${r.title}</td><td contenteditable onblur="updReel(${r.id},'views',this.innerText)">${r.views}</td><td><span class="eng-${r.engClass}" contenteditable onblur="updReel(${r.id},'eng',this.innerText)">${r.eng}</span></td><td><button class="btn sm danger" onclick="D.reels=D.reels.filter(x=>x.id!==${r.id});renderReels();save();">✕</button></td></tr>`).join('');}
function updReel(id,f,val){const r=D.reels.find(x=>x.id===id);if(r){r[f]=val;autoSave();}}
function openAddReel(){openModal(`<div class="modal-title">Ajouter un Reel</div><div class="modal-field"><label>Titre</label><input id="m-t"></div><div class="modal-field"><label>Vues</label><input id="m-v"></div><div class="modal-field"><label>Engagement</label><input id="m-e"></div><div class="modal-field"><label>Niveau</label><select id="m-cl"><option value="hi">Élevé</option><option value="md">Moyen</option><option value="lo">Faible</option></select></div><div class="modal-actions"><button class="btn" onclick="closeModal()">Annuler</button><button class="btn primary" onclick="confirmModal()">Ajouter</button></div>`,()=>{D.reels.push({id:Date.now(),title:gv('m-t'),views:gv('m-v'),eng:gv('m-e'),engClass:gv('m-cl')});renderReels();save();});}

/* PLAN */
function renderPlan(){
  document.getElementById('month-tabs').innerHTML=D.months.map(m=>{const p=monthProg(m);const active=m.id===D.currentMonth;return`<div class="month-tab${active?' active':''}" onclick="D.currentMonth='${m.id}';renderPlan();" style="${active?'background:'+m.color+';':''}">`+`<span class="tab-month">${m.label}</span><span class="tab-sub">${active?'En cours':p+'%'}</span>`+`<div class="tab-bar" style="width:${p}%;background:${active?'rgba(255,255,255,.4)':m.color}"></div></div>`;}).join('');
  const m=D.months.find(x=>x.id===D.currentMonth);if(!m){document.getElementById('plan-content').innerHTML='';return;}
  const p=monthProg(m);
  document.getElementById('plan-content').innerHTML=`
  <div class="plan-header-card">
    <div style="display:flex;align-items:flex-start;justify-content:space-between;gap:12px;margin-bottom:10px;flex-wrap:wrap;">
      <div style="flex:1;min-width:200px;">
        <div class="plan-month-title" contenteditable onblur="updMonthLabel('${m.id}',this.innerText)">${m.label} ${m.year}</div>
        <input class="plan-goal-input" value="${m.goal}" placeholder="Objectif du mois..." onchange="updMonthGoal('${m.id}',this.value)">
      </div>
      <div style="text-align:right;flex-shrink:0;">
        <div style="font-size:22px;font-weight:700;color:${m.color};">${p}%</div>
        <div style="font-size:10px;color:var(--text-3);">complété</div>
        <button class="btn sm danger" style="margin-top:6px;" onclick="deleteMonth('${m.id}')">Supprimer</button>
      </div>
    </div>
    <div class="prog-bar-wrap"><div class="prog-bar-fill" style="width:${p}%;background:${m.color};"></div></div>
  </div>
  <div class="card">
    <div class="card-hd"><span class="card-title">Axes d'amélioration</span><button class="btn sm" onclick="addAxe('${m.id}')">+</button></div>
    <div class="axes-grid">${m.improvements.map((txt,i)=>`<div class="axe-item"><div class="axe-dot"></div><div class="axe-txt" contenteditable onblur="updAxe('${m.id}',${i},this.innerText)">${txt}</div><span class="del-x" onclick="delAxe('${m.id}',${i})">✕</span></div>`).join('')}</div>
  </div>
  <div class="weeks-grid">${m.weeks.map((w,wi)=>renderWeekCard(m,w,wi)).join('')}</div>`;
}

function renderWeekCard(m,w,wi){
  const done=w.tasks.filter(t=>t.done).length;
  return`<div class="week-card">
    <div class="week-hd">
      <div class="week-badge" contenteditable onblur="updWeekNum('${m.id}',${wi},this.innerText)">${w.num}</div>
      <input class="week-dates" value="${w.dates}" onblur="updWeekDates('${m.id}',${wi},this.value)" placeholder="Dates...">
      <span style="font-size:10px;color:var(--text-3);flex-shrink:0;">${done}/${w.tasks.length}</span>
      <span class="week-del" onclick="delWeek('${m.id}',${wi})">✕</span>
    </div>
    <div class="week-body">
      ${w.tasks.map(t=>{
        const lbl=getLabel(t.labelId);
        const platBadges=(t.platforms||[]).map(pid=>{const pl=getPlatform(pid);return`<span class="plat-badge" style="border-color:${pl.color}33;color:${pl.color};">${pl.name}</span>`;}).join('');
        return`<div class="task-row">
          <div class="task-cb${t.done?' done':''}" onclick="toggleTask('${m.id}',${wi},${t.id})"></div>
          <div class="task-main" onclick="openTaskDetail('${m.id}',${wi},${t.id})">
            <div style="display:flex;align-items:center;flex-wrap:wrap;gap:3px;">
              <span class="task-name${t.done?' done':''}">${t.text}</span>
              <span class="task-tag" style="background:${lbl.color}22;color:${lbl.color};">${lbl.name}</span>
            </div>
            ${platBadges?`<div class="task-platforms">${platBadges}</div>`:''}
            ${t.detail?`<div class="task-detail-preview">${t.detail}</div>`:''}
            ${t.datePublication?`<div class="task-dates-row"><span>📅 Pub : ${formatDate(t.datePublication)}</span>${t.dateEchange?`<span>💬 Éch : ${formatDate(t.dateEchange)}</span>`:''}</div>`:''}
          </div>
          <span class="task-del-btn" onclick="delTask('${m.id}',${wi},${t.id})">✕</span>
        </div>`;
      }).join('')}
      <div class="add-task-row">
        <input class="add-task-input" id="ai-${m.id}-${wi}" placeholder="Nouvelle tâche..." onkeydown="if(event.key==='Enter'){addTask('${m.id}',${wi});event.preventDefault();}">
        <select class="tag-sel" id="at-${m.id}-${wi}">${D.labels.map(l=>`<option value="${l.id}">${l.name}</option>`).join('')}</select>
        <button class="btn primary sm" onclick="addTask('${m.id}',${wi})">+</button>
      </div>
    </div>
  </div>`;
}

function toggleTask(mid,wi,tid){const m=D.months.find(x=>x.id===mid);const t=m.weeks[wi].tasks.find(x=>x.id===tid);if(t){t.done=!t.done;renderPlan();save();}}
function delTask(mid,wi,tid){const m=D.months.find(x=>x.id===mid);m.weeks[wi].tasks=m.weeks[wi].tasks.filter(x=>x.id!==tid);renderPlan();save();}
function delWeek(mid,wi){const m=D.months.find(x=>x.id===mid);m.weeks.splice(wi,1);renderPlan();save();}
function addTask(mid,wi){const m=D.months.find(x=>x.id===mid);const inp=document.getElementById('ai-'+mid+'-'+wi);const tagEl=document.getElementById('at-'+mid+'-'+wi);if(!inp)return;const txt=inp.value.trim();if(!txt)return;m.weeks[wi].tasks.push({id:Date.now(),text:txt,labelId:tagEl?tagEl.value:(D.labels[0]?D.labels[0].id:''),platforms:[],detail:'',dateEchange:'',datePublication:'',done:false});inp.value='';renderPlan();save();}
function updMonthLabel(mid,val){const m=D.months.find(x=>x.id===mid);if(m){m.label=val;autoSave();renderPlan();}}
function updMonthGoal(mid,val){const m=D.months.find(x=>x.id===mid);if(m){m.goal=val;autoSave();}}
function updWeekNum(mid,wi,val){const m=D.months.find(x=>x.id===mid);m.weeks[wi].num=val;autoSave();}
function updWeekDates(mid,wi,val){const m=D.months.find(x=>x.id===mid);m.weeks[wi].dates=val;autoSave();}
function addAxe(mid){const m=D.months.find(x=>x.id===mid);m.improvements.push('Nouvel axe');renderPlan();save();}
function delAxe(mid,i){const m=D.months.find(x=>x.id===mid);m.improvements.splice(i,1);renderPlan();save();}
function updAxe(mid,i,val){const m=D.months.find(x=>x.id===mid);m.improvements[i]=val;autoSave();}
function deleteMonth(mid){if(D.months.length<=1){showNotif('Il faut au moins un mois !');return;}D.months=D.months.filter(x=>x.id!==mid);D.currentMonth=D.months[0].id;renderPlan();save();}
function openAddMonth(){openModal(`<div class="modal-title">Nouveau mois</div><div class="modal-field"><label>Nom du mois</label><input id="m-n" placeholder="ex: Août"></div><div class="modal-field"><label>Année</label><input id="m-y" value="2026"></div><div class="modal-field"><label>Objectif</label><input id="m-g"></div><div class="modal-field"><label>Couleur</label><input id="m-c" value="#1D9E75"></div><div class="modal-actions"><button class="btn" onclick="closeModal()">Annuler</button><button class="btn primary" onclick="confirmModal()">Créer</button></div>`,()=>{const id=gv('m-n').toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'').replace(/\s+/g,'_');D.months.push({id,label:gv('m-n'),year:gv('m-y'),color:gv('m-c'),goal:gv('m-g'),improvements:['Axe 1'],weeks:[{id:'s1',num:'Semaine 1',dates:'',tasks:[]}]});D.currentMonth=id;renderPlan();save();});}
function openAddWeek(){const m=D.months.find(x=>x.id===D.currentMonth);if(!m)return;openModal(`<div class="modal-title">Ajouter une semaine — ${m.label}</div><div class="modal-field"><label>Titre</label><input id="m-n" value="Semaine ${m.weeks.length+1}"></div><div class="modal-field"><label>Dates</label><input id="m-d" placeholder="ex: 14 – 20 avril"></div><div class="modal-actions"><button class="btn" onclick="closeModal()">Annuler</button><button class="btn primary" onclick="confirmModal()">Créer</button></div>`,()=>{m.weeks.push({id:'s'+Date.now(),num:gv('m-n'),dates:gv('m-d'),tasks:[]});renderPlan();save();});}

function openTaskDetail(mid,wi,tid){
  const m=D.months.find(x=>x.id===mid);const t=m.weeks[wi].tasks.find(x=>x.id===tid);if(!t)return;
  const platToggles=D.platforms.map(p=>{const on=(t.platforms||[]).includes(p.id);return`<div class="plat-toggle${on?' on':''}" style="${on?'border-color:'+p.color+';color:'+p.color+';background:'+p.color+'18;':''}" onclick="togglePlatform('${mid}',${wi},${tid},'${p.id}',this)">${p.name}</div>`;}).join('');
  const tagOptions=D.labels.map(l=>{const sel=l.id===t.labelId;return`<div class="tag-option${sel?' sel':''}" style="${sel?'background:'+l.color+'22;color:'+l.color+';border-color:'+l.color+';':''}" onclick="selectTaskLabel('${mid}',${wi},${tid},'${l.id}',this)">${l.name}</div>`;}).join('');
  openModal(`<div class="modal-title">Détail de la tâche</div>
    <div class="task-detail-section"><div class="task-detail-label">Titre</div><input id="td-title" value="${t.text.replace(/"/g,'&quot;')}" style="width:100%;border:1px solid var(--border-md);border-radius:var(--r);padding:8px 10px;font-size:14px;font-weight:500;outline:none;background:var(--bg);"></div>
    <div class="task-detail-section"><div class="task-detail-label">Étiquette</div><div class="tag-list" id="td-tag-list">${tagOptions}</div></div>
    <div class="task-detail-section"><div class="task-detail-label">Plateformes</div><div class="plat-toggles" id="td-plat-list">${platToggles}</div></div>
    <div class="task-detail-section"><div class="task-detail-label">Description / Brief</div><textarea class="detail-textarea" id="td-detail">${t.detail||''}</textarea></div>
    <div class="task-detail-section"><div class="task-detail-label">Dates</div><div class="date-row"><div class="date-field"><label>Date d'échange</label><input type="date" id="td-echange" value="${t.dateEchange||''}"></div><div class="date-field"><label>Date de publication</label><input type="date" id="td-pub" value="${t.datePublication||''}"></div></div></div>
    <div class="section-divider"></div>
    <div class="task-detail-section"><label style="display:flex;align-items:center;gap:8px;cursor:pointer;font-size:13px;"><div class="task-cb${t.done?' done':''}" id="td-done-cb" onclick="this.classList.toggle('done')"></div>Marquer comme terminé</label></div>
    <div class="modal-actions"><button class="btn danger" onclick="delTask('${mid}',${wi},${tid});closeModal();">Supprimer</button><button class="btn" onclick="closeModal()">Annuler</button><button class="btn primary" onclick="saveTaskDetail('${mid}',${wi},${tid})">Sauvegarder</button></div>`,null);
}
function togglePlatform(mid,wi,tid,pid,el){const m=D.months.find(x=>x.id===mid);const t=m.weeks[wi].tasks.find(x=>x.id===tid);if(!t.platforms)t.platforms=[];const pl=getPlatform(pid);if(t.platforms.includes(pid)){t.platforms=t.platforms.filter(x=>x!==pid);el.classList.remove('on');el.style.cssText='';}else{t.platforms.push(pid);el.classList.add('on');el.style.cssText=`border-color:${pl.color};color:${pl.color};background:${pl.color}18;`;}}
function selectTaskLabel(mid,wi,tid,lid,el){const m=D.months.find(x=>x.id===mid);const t=m.weeks[wi].tasks.find(x=>x.id===tid);if(!t)return;const lbl=getLabel(lid);document.querySelectorAll('.tag-option').forEach(x=>{x.classList.remove('sel');x.style.cssText='';});t.labelId=lid;el.classList.add('sel');el.style.cssText=`background:${lbl.color}22;color:${lbl.color};border-color:${lbl.color};`;}
function saveTaskDetail(mid,wi,tid){const m=D.months.find(x=>x.id===mid);const t=m.weeks[wi].tasks.find(x=>x.id===tid);if(!t)return;t.text=document.getElementById('td-title').value;t.detail=document.getElementById('td-detail').value;t.dateEchange=document.getElementById('td-echange').value;t.datePublication=document.getElementById('td-pub').value;t.done=document.getElementById('td-done-cb').classList.contains('done');closeModal();renderPlan();renderCalendar();save();}

/* CALENDAR */
function renderCalendar(){
  if(!D.calYear)D.calYear=2026;if(D.calMonth===undefined)D.calMonth=3;
  const y=D.calYear,mo=D.calMonth;
  const months_fr=['Janvier','Février','Mars','Avril','Mai','Juin','Juillet','Août','Septembre','Octobre','Novembre','Décembre'];
  document.getElementById('cal-title').textContent=months_fr[mo]+' '+y;
  document.getElementById('cal-header').innerHTML=['Lun','Mar','Mer','Jeu','Ven','Sam','Dim'].map(d=>`<div class="cal-header-cell">${d}</div>`).join('');
  const firstDay=new Date(y,mo,1);let startDow=firstDay.getDay();if(startDow===0)startDow=7;startDow--;
  const daysInMonth=new Date(y,mo+1,0).getDate();const daysInPrev=new Date(y,mo,0).getDate();const today=new Date();
  const tasksByDate={};
  D.months.forEach(m=>m.weeks.forEach(w=>w.tasks.forEach(t=>{if(t.datePublication){const k=t.datePublication;if(!tasksByDate[k])tasksByDate[k]=[];tasksByDate[k].push({...t,monthId:m.id});}})));
  const cells=[];
  for(let i=0;i<startDow;i++)cells.push({day:daysInPrev-startDow+1+i,cur:false});
  for(let d=1;d<=daysInMonth;d++)cells.push({day:d,cur:true});
  const rem=(7-cells.length%7)%7;for(let i=1;i<=rem;i++)cells.push({day:i,cur:false});
  document.getElementById('cal-body').innerHTML=cells.map(c=>{
    const isToday=c.cur&&c.day===today.getDate()&&mo===today.getMonth()&&y===today.getFullYear();
    const dk=`${y}-${String(mo+1).padStart(2,'0')}-${String(c.day).padStart(2,'0')}`;
    const dayTasks=c.cur?(tasksByDate[dk]||[]):[];
    return`<div class="cal-day${isToday?' today':''}${!c.cur?' other-month':''}"><div class="cal-day-num">${c.day}</div>${dayTasks.map(t=>{const lbl=getLabel(t.labelId);return`<span class="cal-task-chip${t.done?' done':''}" style="background:${lbl.color}22;color:${lbl.color};" onclick="openTaskFromCal('${t.monthId}','${t.id}')">${t.text.slice(0,16)}${t.text.length>16?'…':''}</span>`;}).join('')}</div>`;
  }).join('');
  const unsched=allTasks().filter(t=>!t.datePublication&&!t.done);
  document.getElementById('cal-unscheduled').innerHTML=unsched.length===0?'<p style="color:var(--text-3);font-size:13px;">Toutes les tâches ont une date ✓</p>':unsched.map(t=>{const lbl=getLabel(t.labelId);return`<div style="display:flex;align-items:center;gap:8px;padding:7px 0;border-bottom:1px solid var(--border);"><span class="task-tag" style="background:${lbl.color}22;color:${lbl.color};">${lbl.name}</span><span style="font-size:13px;flex:1;">${t.text}</span><span style="font-size:11px;color:var(--text-3);">Sans date</span></div>`;}).join('');
}
function calPrev(){D.calMonth--;if(D.calMonth<0){D.calMonth=11;D.calYear--;}save();renderCalendar();}
function calNext(){D.calMonth++;if(D.calMonth>11){D.calMonth=0;D.calYear++;}save();renderCalendar();}
function openTaskFromCal(mid,tid){const m=D.months.find(x=>x.id===mid);if(!m)return;for(let wi=0;wi<m.weeks.length;wi++){const t=m.weeks[wi].tasks.find(x=>x.id==tid);if(t){openTaskDetail(mid,wi,t.id);return;}}}

/* TIMELINE */
function renderTimeline(){document.getElementById('timeline-grid').innerHTML=D.months.map(m=>{const p=monthProg(m);const allT=m.weeks.flatMap(w=>w.tasks);return`<div class="tl-row"><div class="tl-label" style="background:${m.color}18;"><span style="font-size:13px;font-weight:700;color:${m.color};">${m.label}</span><span style="font-size:10px;color:${m.color};opacity:.7;">${m.year}</span><span style="font-size:17px;font-weight:700;color:${m.color};margin-top:3px;">${p}%</span></div><div class="tl-content"><div class="tl-goal">${m.goal}</div><div class="tl-chips">${allT.slice(0,6).map(t=>`<span class="tl-chip${t.done?' done':''}">${t.text.slice(0,26)}${t.text.length>26?'…':''}</span>`).join('')}${allT.length>6?`<span class="tl-chip" style="opacity:.4;">+${allT.length-6}</span>`:''}</div><div class="tl-prog-bar"><div class="tl-prog-fill" style="width:${p}%;background:${m.color};"></div></div><div style="display:flex;justify-content:space-between;font-size:11px;color:var(--text-3);margin-top:3px;"><span>${allT.filter(t=>t.done).length}/${allT.length} tâches</span><span onclick="D.currentMonth='${m.id}';document.querySelector('[data-view=plan]').click();" style="cursor:pointer;color:${m.color};font-weight:600;">Ouvrir →</span></div></div></div>`;}).join('');}

/* ADS */
function renderAds(){document.getElementById('ads-grid').innerHTML=D.ads.map(a=>`<div class="ad-card" style="border:1px solid var(--border);border-radius:var(--r-lg);padding:14px;background:var(--surface);"><div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:8px;"><div style="display:flex;align-items:center;gap:6px;font-size:13px;font-weight:600;"><div style="width:10px;height:10px;background:${a.color};border-radius:50%;"></div><span contenteditable onblur="a.platform=this.innerText;autoSave();">${a.platform}</span></div><div style="display:flex;gap:6px;align-items:center;"><span style="font-size:13px;font-weight:600;color:var(--brand-dark);" contenteditable onblur="a.spent=this.innerText;autoSave();">${a.spent}</span><button class="btn sm danger" onclick="D.ads=D.ads.filter(x=>x.id!==${a.id});renderAds();save();">✕</button></div></div><div style="font-size:12px;color:var(--text-3);margin-bottom:6px;" contenteditable onblur="a.campaign=this.innerText;autoSave();">${a.campaign}</div><div class="ad-stat-row">${a.stats.slice(0,3).map((s,si)=>`<div class="ad-stat"><div class="ad-stat-val" contenteditable onblur="D.ads.find(x=>x.id===${a.id}).stats[${si}].v=this.innerText;autoSave();">${s.v}</div><div class="ad-stat-lbl">${s.l}</div></div>`).join('')}</div><div class="ad-stat-row" style="margin-top:5px;">${a.stats.slice(3).map((s,si)=>`<div class="ad-stat"><div class="ad-stat-val" contenteditable onblur="D.ads.find(x=>x.id===${a.id}).stats[${si+3}].v=this.innerText;autoSave();">${s.v}</div><div class="ad-stat-lbl">${s.l}</div></div>`).join('')}</div><div style="margin-top:9px;padding:8px;background:${a.noteColor};border-radius:var(--r);font-size:12px;color:${a.noteTxt};" contenteditable onblur="a.note=this.innerText;autoSave();">${a.note}</div></div>`).join('');document.getElementById('ads-summary').innerHTML=[{v:'130,37€',l:'Budget total',d:'+74%',up:true},{v:'34,41K',l:'Impressions',d:'+181%',up:true},{v:'3 279',l:'Clics',d:'+265%',up:true},{v:'0,08€',l:'CPC moyen',d:'-34%',up:false}].map(s=>`<div style="background:var(--bg);border-radius:var(--r);padding:11px;text-align:center;"><div style="font-size:18px;font-weight:700;" contenteditable>${s.v}</div><div style="font-size:11px;color:var(--text-3);">${s.l}</div><span class="delta ${s.up?'up':'dn'}">${s.d}</span></div>`).join('');}
function openAddAd(){openModal(`<div class="modal-title">Ajouter une campagne</div><div class="modal-field"><label>Plateforme</label><input id="m-p"></div><div class="modal-field"><label>Couleur</label><input id="m-c" value="#1877F2"></div><div class="modal-field"><label>Nom campagne</label><input id="m-n"></div><div class="modal-field"><label>Budget dépensé</label><input id="m-s"></div><div class="modal-field"><label>Note</label><textarea id="m-note" style="height:60px;resize:none;"></textarea></div><div class="modal-actions"><button class="btn" onclick="closeModal()">Annuler</button><button class="btn primary" onclick="confirmModal()">Ajouter</button></div>`,()=>{D.ads.push({id:Date.now(),platform:gv('m-p'),color:gv('m-c'),campaign:gv('m-n'),spent:gv('m-s'),stats:[{v:'0',l:'Impressions'},{v:'0',l:'Clics'},{v:'0%',l:'CTR'},{v:'0€',l:'CPM'},{v:'0€',l:'CPC'},{v:'0',l:'Résultats'}],note:gv('m-note'),noteColor:'#E1F5EE',noteTxt:'#085041'});renderAds();save();});}

/* COMPETITORS */
function renderCompFb(){document.getElementById('comp-fb-list').innerHTML=D.competitors_fb.sort((a,b)=>parseFloat(b.engagement)-parseFloat(a.engagement)).map((c,i)=>renderCompCard(c,i,'fb')).join('');}
function renderCompIg(){document.getElementById('comp-ig-list').innerHTML=D.competitors_ig.sort((a,b)=>parseFloat(b.engagement)-parseFloat(a.engagement)).map((c,i)=>renderCompCard(c,i,'ig')).join('');}
function renderCompCard(c,i,type){
  const posClass=i===0?'pos-1':i===1?'pos-2':i===2?'pos-3':'pos-other';
  const posLabel=i===0?'🥇 1er':i===1?'🥈 2ème':i===2?'🥉 3ème':`#${i+1}`;
  const extraStats=type==='fb'?`<div class="comp-stat"><div class="comp-stat-val" contenteditable onblur="updComp('${type}',${c.id},'publications',this.innerText)">${c.publications}</div><div class="comp-stat-lbl">Publications</div></div>`:
    `<div class="comp-stat"><div class="comp-stat-val" contenteditable onblur="updComp('${type}',${c.id},'reels',this.innerText)">${c.reels||'—'}</div><div class="comp-stat-lbl">Reels</div></div><div class="comp-stat"><div class="comp-stat-val" contenteditable onblur="updComp('${type}',${c.id},'publications',this.innerText)">${c.publications||'—'}</div><div class="comp-stat-lbl">Pubs</div></div>`;
  return`<div class="comp-card${c.isMilton?' is-milton':''}">
    ${!c.isMilton?`<span class="comp-del" onclick="delComp('${type}',${c.id})">✕</span>`:''}
    <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:4px;flex-wrap:wrap;gap:6px;">
      <div class="comp-name" contenteditable onblur="updComp('${type}',${c.id},'name',this.innerText)">${c.name}</div>
      <span class="comp-position-badge ${posClass}">${posLabel}${c.isMilton?' ★':''}</span>
    </div>
    <div class="comp-stats-grid">
      <div class="comp-stat"><div class="comp-stat-val" contenteditable onblur="updComp('${type}',${c.id},'subs',this.innerText)">${c.subs}</div><div class="comp-stat-lbl">Abonnés</div></div>
      <div class="comp-stat"><div class="comp-stat-val" style="color:${c.engClass==='hi'?'#085041':c.engClass==='md'?'#412402':'#888'};" contenteditable onblur="updComp('${type}',${c.id},'engagement',this.innerText)">${c.engagement}</div><div class="comp-stat-lbl">Engagement</div></div>
      ${extraStats}
    </div>
    <div class="comp-notes" contenteditable onblur="updComp('${type}',${c.id},'notes',this.innerText)">${c.notes||'Notes sur ce concurrent...'}</div>
  </div>`;
}
function updComp(type,id,f,val){const arr=type==='fb'?D.competitors_fb:D.competitors_ig;const c=arr.find(x=>x.id===id);if(c){c[f]=val;autoSave();}}
function delComp(type,id){if(type==='fb'){D.competitors_fb=D.competitors_fb.filter(x=>x.id!==id);renderCompFb();}else{D.competitors_ig=D.competitors_ig.filter(x=>x.id!==id);renderCompIg();}save();}
function openAddCompetitor(){openModal(`<div class="modal-title">Ajouter un concurrent</div><div class="modal-field"><label>Nom</label><input id="m-n"></div><div class="modal-field"><label>Réseau</label><select id="m-type"><option value="fb">Facebook</option><option value="ig">Instagram</option></select></div><div class="modal-field"><label>Abonnés</label><input id="m-s"></div><div class="modal-field"><label>Engagement</label><input id="m-e" placeholder="ex: 1,23"></div><div class="modal-field"><label>Publications</label><input id="m-p"></div><div class="modal-field"><label>Niveau</label><select id="m-cl"><option value="hi">Élevé</option><option value="md">Moyen</option><option value="lo">Faible</option></select></div><div class="modal-field"><label>Notes</label><textarea id="m-note" style="height:60px;resize:none;"></textarea></div><div class="modal-actions"><button class="btn" onclick="closeModal()">Annuler</button><button class="btn primary" onclick="confirmModal()">Ajouter</button></div>`,()=>{const type=gv('m-type');const obj={id:Date.now(),name:gv('m-n'),isMilton:false,subs:gv('m-s'),engagement:gv('m-e'),publications:gv('m-p'),reels:'—',notes:gv('m-note'),engClass:gv('m-cl')};if(type==='fb')D.competitors_fb.push(obj);else D.competitors_ig.push(obj);renderCompFb();renderCompIg();save();});}

/* REVIEWS */
function renderReviews(){document.getElementById('reviews-list').innerHTML=D.reviews.map(r=>`<div class="review-item"><span class="review-del" onclick="D.reviews=D.reviews.filter(x=>x.id!==${r.id});renderReviews();save();">✕</span><div class="review-hd"><div class="review-name" contenteditable onblur="r.name=this.innerText;autoSave();">${r.name}</div><div class="review-date" contenteditable onblur="r.date=this.innerText;autoSave();">${r.date}</div></div><div class="review-stars">${'★'.repeat(r.stars)}${'☆'.repeat(5-r.stars)}</div><div class="review-txt" contenteditable onblur="r.text=this.innerText;autoSave();">${r.text}</div>${r.replied?'<span class="review-replied">Répondu ✓</span>':`<button class="btn sm" style="margin-top:5px;" onclick="r.replied=true;renderReviews();save();">Marquer répondu</button>`}</div>`).join('');document.getElementById('nb-avis-display').textContent=D.reviews.length;}
function openAddReview(){openModal(`<div class="modal-title">Ajouter un avis</div><div class="modal-field"><label>Nom</label><input id="m-n"></div><div class="modal-field"><label>Date</label><input id="m-d" placeholder="1 avril 2026"></div><div class="modal-field"><label>Note (1-5)</label><input id="m-s" type="number" min="1" max="5" value="5"></div><div class="modal-field"><label>Commentaire</label><textarea id="m-t" style="height:70px;resize:none;"></textarea></div><div class="modal-field"><label>Statut</label><select id="m-r"><option value="1">Répondu</option><option value="0">Non répondu</option></select></div><div class="modal-actions"><button class="btn" onclick="closeModal()">Annuler</button><button class="btn primary" onclick="confirmModal()">Ajouter</button></div>`,()=>{D.reviews.unshift({id:Date.now(),name:gv('m-n'),date:gv('m-d'),stars:Math.min(5,Math.max(1,parseInt(gv('m-s'))||5)),text:gv('m-t'),replied:gv('m-r')==='1'});renderReviews();save();});}

/* SETTINGS */
function renderSettings(){
  document.getElementById('labels-list').innerHTML=D.labels.map((l,i)=>`<div class="label-item"><div class="label-color-dot" style="background:${l.color};" onclick="pickColor(${i},'label')" title="Changer la couleur"></div><input class="label-name-input" value="${l.name}" onblur="D.labels[${i}].name=this.value;autoSave();renderSettings();" onchange="D.labels[${i}].name=this.value;"><button class="btn sm danger" onclick="D.labels.splice(${i},1);renderSettings();save();">✕</button></div>`).join('');
  document.getElementById('platforms-list').innerHTML=D.platforms.map((p,i)=>`<div class="label-item"><div class="label-color-dot" style="background:${p.color};" onclick="pickColor(${i},'platform')" title="Changer la couleur"></div><input class="label-name-input" value="${p.name}" onblur="D.platforms[${i}].name=this.value;autoSave();renderSettings();" onchange="D.platforms[${i}].name=this.value;"><button class="btn sm danger" onclick="D.platforms.splice(${i},1);renderSettings();save();">✕</button></div>`).join('');
}
function addLabel(){D.labels.push({id:'lbl_'+Date.now(),name:'Nouvelle étiquette',color:'#'+Math.floor(Math.random()*0xFFFFFF).toString(16).padStart(6,'0')});renderSettings();save();}
function addPlatformLabel(){D.platforms.push({id:'plat_'+Date.now(),name:'Nouvelle plateforme',color:'#888888'});renderSettings();save();}
function pickColor(i,type){const cur=type==='label'?D.labels[i].color:D.platforms[i].color;openModal(`<div class="modal-title">Changer la couleur</div><div class="modal-field"><label>Couleur</label><input type="color" id="m-col" value="${cur}" style="width:100%;height:44px;border-radius:var(--r);border:1px solid var(--border-md);cursor:pointer;"></div><div class="modal-actions"><button class="btn" onclick="closeModal()">Annuler</button><button class="btn primary" onclick="confirmModal()">OK</button></div>`,()=>{const c=gv('m-col');if(type==='label')D.labels[i].color=c;else D.platforms[i].color=c;renderSettings();save();});}
function exportData(){const blob=new Blob([JSON.stringify(D,null,2)],{type:'application/json'});const url=URL.createObjectURL(blob);const a=document.createElement('a');a.href=url;a.download='milton_social.json';a.click();}

load();
renderAll();
</script>
</body>
</html>
