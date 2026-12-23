<!DOCTYPE html>
<html lang="ko"><head><meta charset="utf-8">
<meta name="theme-color" content="#2a2926">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>로그인 교회 연간 보고서</title>
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;700&family=Noto+Serif+KR:wght@700&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<style>
:root{--ink:#111;--line:#000;--bg:#eef0f3;--pt:#1f3a5f}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);font-family:'Noto Sans KR',sans-serif;color:var(--ink)}
button{font:inherit;cursor:pointer}
/* ---------- 보고서 양식 (PDF와 동일) ---------- */
.sheet{width:670px;margin:0 auto;font-size:13px;color:#000;background:#fff}
.sheet h1{font:700 28px 'Noto Serif KR',serif;text-align:center;margin:0 0 56px}
.sheet h1 span{display:inline-block;border-bottom:4px double #000;padding:0 14px 2px}
.sheet h1 small{font-size:13px;margin-left:2px}
.sheet .to{text-align:right;font-size:14px;margin-bottom:3px}
.sheet table{width:100%;border-collapse:collapse;table-layout:fixed;border:1.5px solid var(--line)}
.sheet td{border:1px solid var(--line);padding:2px 8px;vertical-align:middle;word-break:keep-all}
.sheet .g{text-align:center;line-height:1.5;font-size:13px}
.sheet .l{letter-spacing:.5px}
.sheet.jip .l{text-align:center;letter-spacing:3px}
.sheet .c{text-align:center}
.sheet .r1{height:33px}.sheet .r2{height:44px}.sheet .rk{height:131px}
.sheet .rk td.k{vertical-align:top;padding:8px 12px;text-align:left;line-height:1.6}
.sheet .dg{height:43px;position:relative;background:linear-gradient(to top right,transparent calc(50% - .6px),#000 calc(50% - .6px),#000 calc(50% + .6px),transparent calc(50% + .6px))}
.sheet .dg b{position:absolute;font-weight:400}
.sheet .dg b:first-child{left:34px;top:6px}.sheet .dg b:last-child{right:34px;bottom:6px}
.sheet .box{border:1.5px solid var(--line);border-top:0;text-align:center}
.sheet .f1{height:43px;line-height:48px;font-size:14px}
.sheet .f2{height:41px;line-height:36px;font-size:14px}
.sheet .f3{height:41px;line-height:36px;font-size:14px;letter-spacing:1px}
.sheet .f4{height:48px;display:flex;align-items:center;justify-content:center;gap:14px;font-size:15px}
.sheet .f4 .sp{width:130px;display:flex;align-items:center;justify-content:flex-end;gap:2px}
.sheet .f4 img.sg{height:42px}
.sheet .logo{display:block;margin:24px auto 0;width:180px;height:auto}
.sheet .dt{word-spacing:2px}
.sheet input,.sheet select,.sheet textarea{border:0;background:#eef4ff;font:inherit;text-align:center;padding:6px 2px;outline:0;border-radius:0;color:#000}
.sheet td.c input,.sheet td.c select{width:100%}
.sheet textarea{width:100%;height:112px;text-align:left;padding:6px 8px;resize:none}
.sheet input:focus,.sheet select:focus,.sheet textarea:focus{background:#dbe8ff}
.sheet input.s{width:56px}.sheet input.y{width:70px}.sheet input.nm{width:110px}
.sheet canvas{width:120px;height:45px;border:1px dashed #889;background:#fff;touch-action:none}
.sheet .np{border:0;background:none;color:#667;font-size:12px;text-decoration:underline;padding:0 0 0 4px}
.page{width:794px;height:1120px;position:relative;overflow:hidden;background:#fff;page-break-after:always}
.page:last-child{page-break-after:auto}
.page .sheet{padding:78px 62px 0;width:794px}
.page .logo{position:absolute;left:50%;bottom:32px;transform:translateX(-50%);margin:0}
.off{position:fixed;left:-10000px;top:0;width:794px}
/* ---------- 작성 화면 ---------- */
.live{padding:14px 10px 90px}
.live .tip{max-width:700px;margin:0 auto 12px;font-size:14px;color:#334;line-height:1.5}
.live .sheet{width:100%;max-width:700px;padding:22px 14px 18px;box-shadow:0 2px 14px #0002;font-size:14px}
.live .sheet h1{margin-bottom:26px;font-size:24px}
.live .sheet td{padding:4px 6px}
.live .sheet input,.live .sheet select,.live .sheet textarea{font-size:16px}
.live .sheet td.c input,.live .sheet td.c select{padding:8px 2px}
.live .sheet .f4{flex-wrap:wrap;height:auto;padding:8px 0}
.big{display:block;margin:18px auto 0;width:100%;max-width:700px;padding:15px;border:0;background:var(--pt);color:#fff;font-size:18px;font-weight:700}
.big:disabled{opacity:.5}
.done{max-width:520px;margin:18vh auto 0;background:#fff;padding:36px 24px;text-align:center;box-shadow:0 2px 14px #0002;line-height:1.7}
.done a,.done button{display:inline-block;margin-top:10px;padding:10px 18px;background:var(--pt);color:#fff;border:0;text-decoration:none}
/* ---------- 관리자 ---------- */
.adm{max-width:980px;margin:0 auto;padding:18px 12px 60px}
.adm h2{margin:0 0 14px;font-size:20px}
.bar{display:flex;flex-wrap:wrap;gap:8px;align-items:center;margin-bottom:10px}
.bar select,.bar input{padding:8px;border:1px solid #bbc;background:#fff;font:inherit}
.btn{padding:8px 13px;border:1px solid var(--pt);background:#fff;color:var(--pt)}
.btn.p{background:var(--pt);color:#fff}.btn.d{border-color:#b3261e;color:#b3261e}
.btn:disabled{opacity:.4}
.tb{width:100%;border-collapse:collapse;background:#fff}
.tb th,.tb td{padding:9px 8px;border-bottom:1px solid #dde;text-align:left;font-size:14px}
.tb th{background:#e4e8f0;font-weight:500}
.tb td.a{white-space:nowrap;text-align:right}
.tb td.a .btn{padding:5px 9px;font-size:13px;margin-left:3px}
.tb-w{overflow-x:auto}
.lg{max-width:340px;margin:20vh auto 0;background:#fff;padding:26px 22px;box-shadow:0 2px 14px #0002}
.lg input{width:100%;padding:11px;margin:12px 0;border:1px solid #bbc;font-size:16px}
.mo{position:fixed;inset:0;background:#000a;overflow:auto;z-index:9;padding:10px}
.mo .mb{position:sticky;top:0;display:flex;gap:8px;justify-content:center;padding:6px;z-index:2}
.mo .page{margin:8px auto;box-shadow:0 2px 14px #0008}
.msg{position:fixed;left:50%;top:14px;transform:translateX(-50%);background:#222;color:#fff;padding:9px 16px;z-index:20;display:none}
#pa{display:none}
@media print{
 @page{size:A4;margin:0}
 body{background:#fff}
 body>*{display:none!important}
 body>#pa{display:block!important}
 .page{box-shadow:none}
}

/* ---------- 교적 앱과 맞춘 컬러 테마 ---------- */
:root{--pt:#2a2926;--ac:#ce8e43;--bg:#f6f3ed;--bd:#e8e8e7;--gr:#57795f;--rd:#a65037}
body{background:var(--bg);color:#211f1a}
.top{background:#2a2926;color:#fff;padding:16px 22px;display:flex;align-items:baseline;gap:10px;border-bottom:3px solid var(--ac)}
.top b{font-size:19px;font-weight:700}.top span{font-size:13px;color:#b9b5ab}
.live .tip{color:#57534b}
.live .sheet{border-radius:20px;border:1px solid var(--bd);box-shadow:none}
.sheet input,.sheet select,.sheet textarea{background:#f8f3e9}
.sheet input:focus,.sheet select:focus,.sheet textarea:focus{background:#f3e7d1;box-shadow:inset 0 0 0 2px var(--ac)}
.sheet canvas{border:1px dashed #b9a98c}
.sheet .np{color:var(--rd)}
.big{background:#2a2926;border-radius:14px}
.big:hover:not(:disabled){background:#41372a}
.done{border-radius:20px;border:1px solid var(--bd);box-shadow:none}
.done a,.done button{background:#2a2926;border-radius:12px}
.done a:hover{background:#41372a}
.adm h2{color:#211f1a}
.bar select,.bar input{border:1px solid #d6d6d5;border-radius:12px}
.btn{border:1px solid #d6d6d5;background:#fff;color:#211f1a;border-radius:12px}
.btn:hover:not(:disabled){border-color:var(--ac)}
.btn.p{background:#2a2926;border-color:#2a2926;color:#fff}
.btn.p:hover:not(:disabled){background:#41372a}
.btn.d{border-color:#e3c5bb;color:var(--rd)}
.tb-w{background:#fff;border:1px solid var(--bd);border-radius:20px}
.tb th{background:#f6f3ed;color:#57534b}
.tb th,.tb td{border-bottom:1px solid #eeeceb}
.chip{display:inline-block;padding:3px 10px;border-radius:999px;background:#e5eee7;color:var(--gr);font-size:13px;font-weight:500}
.lg{border-radius:20px;border:1px solid var(--bd);box-shadow:none}
.lg input{border:1px solid #d6d6d5;border-radius:12px}
.mo{background:#211f1ae6}
.msg{background:#2a2926;border-radius:12px}

/* 보고서 쪽(.page)의 대각선은 회전한 선으로 그립니다 (PDF·이미지 변환 시에도 그대로 나옴) */
.page .sheet .dg{background:none}
.page .sheet .dg::after{content:"";position:absolute;left:0;top:0;width:var(--len,300px);height:0;border-top:1px solid #000;transform-origin:0 0;transform:rotate(var(--ang,8deg))}

.sheet .dgt{display:flex;justify-content:space-between;height:38px;padding:0 30px}
.sheet .dgt span:first-child{align-self:flex-start;padding-top:5px}
.sheet .dgt span:last-child{align-self:flex-end;padding-bottom:5px}

/* ---------- 작성 화면: 부드러운 카드 디자인 ---------- */
.top{border-bottom:0;border-radius:0 0 24px 24px}
.fm{max-width:640px;margin:0 auto;padding:20px 14px 140px}
.fm .hero{background:#fff;border-radius:28px;padding:26px 20px 22px;box-shadow:0 8px 28px rgba(42,41,38,.07);text-align:center;margin-bottom:14px}
.fm .eyebrow{display:inline-block;background:#f6ead9;color:#a8692a;font-size:12.5px;font-weight:700;padding:5px 13px;border-radius:999px;margin-bottom:12px}
.fm h1{font:700 26px 'Noto Serif KR',serif;margin:0}
.fm h1 small{font:400 14px 'Noto Sans KR',sans-serif;color:#7a756a;margin-left:6px}
.fm .to{margin:8px 0 14px;color:#7a756a;font-size:14px}
.fm .yr{display:inline-flex;align-items:center;gap:6px;background:#f8f3e9;border-radius:16px;padding:6px 16px;font-weight:500;font-size:15px}
.fm .yr input{width:64px;border:0;background:transparent;font:inherit;font-size:19px;font-weight:700;text-align:center;outline:0;padding:4px 0;color:#211f1a}
.fm .tip{margin:12px 4px 0;font-size:13.5px;color:#7a756a;line-height:1.55}
.fm .card{background:#fff;border-radius:24px;padding:20px 18px 14px;margin-bottom:14px;box-shadow:0 6px 22px rgba(42,41,38,.06)}
.fm h3{margin:0 0 10px;font-size:16.5px;display:flex;align-items:center;gap:10px}
.fm h3 i{width:26px;height:26px;border-radius:50%;background:#2a2926;color:#fff;font:700 13px 'Noto Sans KR',sans-serif;display:grid;place-items:center}
.fr{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1.05fr);gap:10px;align-items:center;padding:6px 0}
.fr>span{font-size:14.5px;color:#3d3a33;line-height:1.35}
.fm input:not([type=hidden]),.fm textarea{width:100%;border:1.5px solid #eadfcb;background:#fbf8f1;border-radius:14px;padding:12px;font:inherit;font-size:16px;outline:0;color:#211f1a;transition:border-color .15s,box-shadow .15s,background .15s}
.fm input:not([type=hidden]):focus,.fm textarea:focus{border-color:var(--ac);background:#fff;box-shadow:0 0 0 4px rgba(206,142,67,.16)}
.fm input::placeholder,.fm textarea::placeholder{color:#b3ab9b}
.fm .yr input{border:0;background:transparent;box-shadow:none;border-radius:0}
.seg{display:flex;gap:8px}
.seg button{flex:1;padding:12px 6px;border-radius:14px;border:1.5px solid #eadfcb;background:#fbf8f1;font:inherit;font-size:15px;color:#57534b;transition:all .15s}
.seg button.on{background:#2a2926;border-color:#2a2926;color:#fff}
.fm textarea{min-height:112px;resize:none;line-height:1.55;margin-bottom:6px}
.fm .fld{margin:6px 0 14px}
.fm .fld>b{display:block;font-size:14px;font-weight:500;color:#3d3a33;margin-bottom:7px}
.fm .dates{display:flex;align-items:center;gap:6px;flex-wrap:wrap;color:#57534b}
.fm .dates input{width:76px;text-align:center}
.fm canvas{width:100%;max-width:340px;aspect-ratio:8/3;height:auto;border:1.5px dashed #cdb88f;border-radius:18px;background:#fffdf8;touch-action:none;display:block}
.fm .clr{border:0;background:#f4efe4;color:#7a756a;border-radius:999px;padding:7px 14px;font-size:13px;margin-top:8px}
.fm .actions{position:fixed;left:50%;transform:translateX(-50%);bottom:0;width:100%;max-width:640px;padding:14px 14px calc(14px + env(safe-area-inset-bottom));background:linear-gradient(to top,#f6f3ed 72%,rgba(246,243,237,0));display:flex;gap:10px;z-index:5}
.fm .ghost{flex:1;padding:15px 8px;border-radius:16px;border:1.5px solid #d9cfba;background:#fff;color:#3d3a33;font:inherit;font-size:15px;font-weight:500}
.fm .actions .big{flex:1.5;margin:0;width:auto;max-width:none;border-radius:16px;font-size:17px;padding:15px 8px}
.done .ck{width:64px;height:64px;border-radius:50%;background:#e5eee7;color:#57795f;display:grid;place-items:center;font-size:30px;margin:0 auto 14px}
.done h2{margin:0 0 6px}
.pick{display:block;background:#fff;border-radius:24px;padding:22px 20px;margin:12px 0;box-shadow:0 6px 22px rgba(42,41,38,.07);text-align:left;color:#211f1a;text-decoration:none}
.pick b{display:block;font-size:19px}.pick span{color:#7a756a;font-size:14px}
.pick:hover{box-shadow:0 8px 26px rgba(206,142,67,.25)}
.home{max-width:440px;margin:7vh auto 0;padding:0 16px;text-align:center}
.home h2{margin:0 0 4px}.home p{color:#7a756a;margin:0 0 10px}
.fm .yr{white-space:nowrap}
.fm .yr input:not([type=hidden]){width:68px;border:0;background:transparent;box-shadow:none;border-radius:0;padding:4px 0;text-align:center}
.sheet.jang .l{text-align:center;letter-spacing:1px}
.fm .sgw{position:relative;max-width:340px}
.fm .sgph{position:absolute;left:0;right:0;top:0;bottom:0;display:flex;align-items:center;justify-content:center;color:#b3ab9b;font-size:15.5px;pointer-events:none;text-align:center;padding:0 10px}
.fm .sgw.has .sgph{display:none}

/* ---------- 팀 사역 보고서 (문서형 출력 양식) ---------- */
.fm textarea.short{min-height:84px}
.fm textarea.tall{min-height:320px}
.fm .cnt{text-align:right;color:#9a9385;font-size:13px;margin:0 4px 6px}

.tbox{flex:1 1 auto;min-height:0;padding:0 2px;font-size:13.5px;line-height:1.85;color:#1d1c19;text-align:left;white-space:pre-wrap;overflow-wrap:break-word;word-break:keep-all;overflow:hidden;box-sizing:border-box}
.page .sheet.tdoc{height:1120px;display:flex;flex-direction:column;padding:64px 62px 104px;width:794px}
.tdoc h1{font:700 32px 'Noto Serif KR',serif;text-align:left;margin:12px 0 10px;flex:none}
.tdoc h1 span{display:inline;border:0;padding:0}
.tdoc .tmeta{flex:none;display:flex;justify-content:space-between;align-items:center;font-size:13px;color:#7a756a}
.tdoc .tbrand{font-weight:700;color:#a8692a;letter-spacing:1px}
.tdoc .tbar{flex:none;width:56px;height:4px;border-radius:4px;background:#ce8e43;margin-bottom:22px}
.tdoc .tinfo{flex:none;background:#f6f3ed;border-radius:16px;padding:16px 20px;margin-bottom:26px}
.tdoc .tr2{display:flex;gap:20px;margin-bottom:14px}
.tdoc .tr2>div{flex:1}
.tdoc em{display:block;font-style:normal;font-size:12px;color:#8a8478;margin-bottom:5px}
.tdoc .tinfo b{font-size:16px;font-weight:700}
.tdoc .tinfo b.tname{font-size:21px}
.tdoc .tchips{display:flex;flex-wrap:wrap;gap:6px}
.tdoc .tch{background:#fff;border:1px solid #e4dccb;border-radius:999px;padding:3px 12px;font-size:13px;line-height:1.5}
.tdoc .tdim{color:#8a8478}
.tdoc .tsec{flex:none;display:flex;align-items:center;gap:8px;font-weight:700;font-size:15.5px;margin-bottom:12px}
.tdoc .tsec i{width:5px;height:18px;border-radius:3px;background:#ce8e43;display:block}
.tdoc .tsec small{font-weight:400;color:#8a8478;font-size:12px}
.tdoc .tcont{flex:none;display:flex;justify-content:space-between;align-items:baseline;padding-bottom:10px;margin-bottom:20px;border-bottom:2px solid #ce8e43;font-size:13px;color:#7a756a}
.tdoc .tcont b{color:#2a2926;font-size:15px}
.tdoc .tfoot{flex:none;margin-top:16px;padding-top:14px;border-top:1.5px solid #2a2926;text-align:center;font-size:14px;line-height:2}
.tdoc .tfoot p{margin:0}
.tdoc .tfoot .dd{color:#3d3a33}
.page .pgno{position:absolute;right:62px;bottom:46px;font-size:12px;color:#444}
.npw{max-width:760px;margin:8px auto}
.npw textarea{width:100%;height:72vh;border:0;border-radius:16px;background:#fffdf8;color:#211f1a;padding:18px;font:15px/1.75 'Noto Sans KR',sans-serif;outline:0;resize:none;box-sizing:border-box;white-space:pre-wrap}
</style></head><body>
<header class="top"><b>로그인처치</b><span>연간 보고서 · v13</span></header>
<div id="app"></div><div class="msg" id="msg"></div><div id="pa"></div>
<script>
/* ★ 구글 Apps Script 웹 앱 URL을 여기에 붙여넣으세요 */
const API='https://script.google.com/macros/s/AKfycbxBqdsxfKMtvdqKAD2goCJIKS9n0rw2ZRy5OwxD4b9DN-yEfoUqqY9rimktlPGCrwztxw/exec';
const LOGO='data:image/png;base64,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8Mmt0u7DMExISEjbtm01nswEg8GXX3mltLS0HsuK2pMpioqNjU1JSemakpKUlBQdHW02m9Ug40Ag4HA41On04KFD2dnZPM/XdTrlOG7P3r1z5s69+667Wtv47dihQ7du3Tp06JCUlGSz2cxm82nj1+3Oyc7et3//7t27jx07Vr/x63Q6Z8+Z89KLL16kYvTo0aPvvf9+PU4/VRkaERExYvjwiVdc0bNnTzVr15no1rXrqFGjAAAul2t3Wtry5cs3btzodDrr2l8pipJl+c2ZM1NSUhIar162JEmvv/FGQUFBXUW5mpShW7duk6+66tJLL234I1XWTyMTev22RiaTqU+fPpdddtngQYPatm179v1At27dxo4dixDKyMj466+//v7nH1WSar8py7JHjhzZsHHjuLFjW38TqRlntNhFEEKRkZEklUT9kGVZluXIyMiBAweOGjWq9yWXxMbGnuX6pKSknj17Tr7qKp7nd+zcOXv27I0bNwIImbocInEct2LFinvvuScqKoq8ghYXo2Xl5Q6H4+WXX16+YkUDPUQrD3k4jouJiencuXNqamqP7t3btmsXFRmpcb767rvvduzYUdcRjTEWRdFiNo8ePXrixIl9e/e2nSFFQCV8MJh+8OCSpUtXrlxZXl5ep8w8HMf9/PPPEydMOPt4adbxO3Jk7969zzF+AeiZmnrVVVcJgnBq/AJA13H8rly58t57742Jjr7oxKgoijPfesvpdNZ1qyQIgtVqve22226+6aakpKQ6fTY0NHTUyJGjRo48fvz47DlzFi5cGAgE6rT8Mwyj5qL/5JNPGssF+49589atW1engYoxFgShS5cu995zz+jRoxt32W7OuMILRoZGRkaOGzfu6smTe/ToUdcNQNeuXbt27Tp58uSZM2fu2r27Tm8TIfTPP/+cF2K0rKysZknVM/2omJgY0rXqt4x17NjxumuvHT9+fJs2ber0cb1eP3zYsGFDhy5esuS9994rLS3VPjeqVXlWr149ZcoU8iJaFoZhcnJyHnjwwT179jTE/03VoGazuWvXroMHDRo4cGDnzp3rcV6Rnp7+408/1fWkTpZliqImXXHFXXfd1fVctdRP9WGDoW/fvn379r196tRvvvnmn0WLtMsymqaLiormzJ37xOOPt9T4VRSlY8eOV0+ePGHChLr6Kel0umFDhw4dMmTpsmXvvvtuSUlJncZvaWnp6lWrbrvttotOjC5YsGDLli11UqLqPmn4sGFPPPFESkpKQ+7eoUOHl1588cpJk97/4IPt27fXaf+k1+tXr1mzfMWKiRMmNLwd8vPzv/rqqzoZI9UV/Z67777vvvuaswghodatkcViufnmm2+fOrWBlukePXp8++23zz33nGrM0PgplmV37dqVm5tb141Z81NeXq59pLd4Jd7zC3V3mpSYOHXq1Kuuuqoh0wKE8MpJkzp36jT98cePHz+ufT2jKGrFypU333xz6wmUvjhRvSbUSsX1+LiiKJIkGQyG1B49Lr/88uHDh3fs2LHejp6yLH/8ySdqrdE6zauJiYkzZswYM3p0/e7brl27t956a9DgwTNnznS73Rqfn+O4xYsX3z51akRERPOP34SEhDtuv33y5MkhISENGb9XTJyY3LHjo489lpOTU6fxq24mqYtqAJeVlX39zTd1MiMrioIxfvjhh7/88ssGKtFKevXq9d233959991qVFqdPvv55597PJ6GP8M3335bXFysvSkkSQoNDX3/vfdmzJhBlGgLghASBGHIkCE//fTTC88/3yhuG2az+e2337700kt5QdA+g7hcrq3btrX+FnNozv4DIQw/13kcoeqcACGcOnXqnLlzp06d2ijTQufOnT/5+OPo6GjtBZZYlj106FBubi55Iy2OGuxSj47E83xkZOTU22778YcfZs+efe+993bp0qUhAfj//vvv5s2b62QW5Xm+f79+P/34Y72VaCVXTpr02axZ4eHhGrsxTdMFBQWrV69u5vELALjtttvmzp07derUhijRquP3s1mzYmNjtY9fhmEOHjqUk5MDLqrUTr/Nnn3ixAntXVxRFJ1O9+Ybbzz6yCON69Go1+ufnjHj+eefV+WF9mk3MzPzj3nzGnj3gwcPLl68WLsZTJKk6KioLz7/fOz5cCx7YS//HMc99dRT33z9dY/u3Rvxm41G4+uvvZaYkKB9EoEQ/vfff62/0Vwul8bzB4qiSPSS9pU7KTHxs1mzXnzhhajIyEb85uTk5JdefJGiKI1+OxBCj8ezc9cu8lLOL9QjR0mSunbt+vJLL83/888XX3yxT58+DV9qRVH84ccfMcbaDx55nh81atTnn38eHx/fKL+ub9++H37wgdls1piykKKoZcuXN1t+Q14QEhISPps166UXX4xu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';
const $=s=>document.querySelector(s);
const x=s=>String(s??'').replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const SPIR=['가족기도회 유무','성 경 통 독 회 수','새벽기도회 참석수','주일낮예배 참석수','주일밤(오후)예배참석수','수요 기도회 참석수','사경회/부흥회 참석수'];
const K={kwon:'권사',jip:'집사',jang:'장로',team:'팀'};
const T={
 권사:{h:'권사 보고서',s:'(당회, 구역회)',to:'회장 귀하',role:'권 사',cls:'kwon',tithe:'십일조이행여부 (O,X)',svc:['기도회 인도한 수','병자 위문(방문) 한 수','낙심자 권면한 수','개인 전도한 수']},
 집사:{h:'집사 보고서',s:'(당회)',to:'당회장 귀하',role:'집 사',cls:'jip',tithe:'십 일 조 이 행 여 부',svc:['당회 부서 및 기관','회 의 참 석 수','봉 사 활 동 일 수','주 요 활 동 일 수']}
};
T.장로={h:'장로 보고서',s:'(당회, 구역회, 지방회)',to:'회장 귀하',role:'장 로',cls:'jang',tithe:'십 일 조 이 행 여 부',svc:['설 교 한 수','교 회 학 교 인 도 한 수','성례(세례,성찬,장례) 도운 수','개 인 전 도 한 수']};
const TXT=i=>i===8; // 집사 '당회 부서 및 기관'만 글자 입력
function R(d,e){
 const t=T[d.type],v=d.v||[],n=new Date();
 const c=i=>{
  if(!e)return x(v[i]);
  if(i===0)return `<select data-i="0"><option></option><option>유</option><option>무</option></select>`;
  if(i===7)return `<select data-i="7"><option></option><option>O</option><option>X</option></select>`;
  return `<input data-i="${i}" ${TXT(i)&&d.type==='집사'?'':'inputmode="numeric"'} autocomplete="off">`;
 };
 const sp=SPIR.map((l,i)=>`<tr class="r1">${i?'':'<td rowspan="7" class="g">영<br><br>적<br><br>생<br><br>활</td>'}<td class="l">${l}</td><td class="c">${c(i)}</td></tr>`).join('');
 const sv=t.svc.map((l,i)=>`<tr class="r2">${i?'':'<td rowspan="4" class="g">교<br>회<br>봉<br>사<br>생<br>활</td>'}<td class="l">${l}</td><td class="c">${c(8+i)}</td></tr>`).join('');
 const yr=e?`<input id="yr" class="y" value="${n.getFullYear()}" inputmode="numeric">`:x(d.y);
 const dt=e?`<input id="dy" class="y" value="${n.getFullYear()}" inputmode="numeric"> 년 &nbsp;<input id="dm" class="s" value="${n.getMonth()+1}" inputmode="numeric"> 월 &nbsp;<input id="dd" class="s" value="${n.getDate()}" inputmode="numeric"> 일`:`${x(d.dy)} 년 &nbsp;&nbsp;${x(d.dm)} 월 &nbsp;&nbsp;${x(d.dd)} 일`;
 const who=e?`<span>${t.role}</span><input id="nm" class="nm" placeholder="성함" autocomplete="name"><span class="sp"><canvas id="sg" width="240" height="90"></canvas><button type="button" class="np" id="cl">지우기</button></span>`
  :`<span>${t.role}</span><span style="min-width:90px;text-align:center">${x(d.name)}</span><span class="sp">${d.sig?`<img class="sg" src="${d.sig}">`:'(인)'}</span>`;
 return `<div class="sheet ${t.cls}"><h1><span>${t.h}<small>${t.s}</small></span></h1><div class="to">${t.to}</div>
<table><colgroup><col style="width:14%"><col style="width:31%"><col></colgroup>
<tr><td colspan="2" class="dg"><div class="dgt"><span>구분</span><span>년도</span></div></td><td class="c">${yr} 년도 (연간)</td></tr>
${sp}
<tr class="r2"><td class="g">의무부담생활</td><td class="l">${t.tithe}</td><td class="c">${c(7)}</td></tr>
${sv}
<tr class="rk"><td class="g">기 &nbsp;&nbsp;타</td><td colspan="2" class="k">${e?'<textarea id="etc"></textarea>':x(d.etc).replace(/\n/g,'<br>')}</td></tr></table>
<div class="box"><div class="f1">위와 같이 보고합니다.</div><div class="f2 dt">${dt}</div><div class="f3">로그인 교회</div><div class="f4">${who}</div></div>
<img class="logo" src="${LOGO}" alt="Login Church"></div>`;
}
const pages=l=>l.flatMap(d=>d.type==='팀'?teamPages(d):[R(d,false)]).map(h=>`<div class="page">${h}</div>`).join('');
function msg(s){const m=$('#msg');m.textContent=s;m.style.display='block';clearTimeout(msg.t);msg.t=setTimeout(()=>m.style.display='none',2600)}
async function api(a){
 const r=await fetch(API,{method:'POST',body:JSON.stringify(a)});
 return r.json();
}
const FL={
 권사:['가족기도회 유무','성경 통독 횟수','새벽기도회 참석 횟수','주일 낮 예배 참석 횟수','주일 밤(오후) 예배 참석 횟수','수요 기도회 참석 횟수','사경회/부흥회 참석 횟수','십일조 이행 여부','기도회 인도한 수','병자 위문(방문)한 수','낙심자 권면한 수','개인 전도한 수'],
 집사:['가족기도회 유무','성경 통독 횟수','새벽기도회 참석 횟수','주일 낮 예배 참석 횟수','주일 밤(오후) 예배 참석 횟수','수요 기도회 참석 횟수','사경회/부흥회 참석 횟수','십일조 이행 여부','당회 부서 및 기관','회의 참석 수','봉사 활동 일수','주요 활동 일수']
};
FL.장로=FL.집사.slice(0,8).concat(['설교한 수','교회학교 인도한 수','성례(세례·성찬·장례) 도운 수','개인 전도한 수']);
/* ---------- 팀 사역 보고서 ---------- */
function teamHTML(d,o){
 const dt=`${x(d.dy)}년 ${x(d.dm)}월 ${x(d.dd)}일`;
 const mem=String(d.members||'').split(/[,，、\n]+/).map(s=>s.trim()).filter(Boolean);
 const chips=mem.length?mem.map(m=>`<span class="tch">${x(m)}</span>`).join(''):'<span class="tdim">-</span>';
 const lead=x(d.leader)||'-';
 const head=o.first
  ?`<div class="tmeta"><span class="tbrand">로그인 교회</span><span>${x(d.y)}년도 · 연간 보고</span></div>
 <h1><span>팀 사역 보고서</span></h1><div class="tbar"></div>
 <div class="tinfo"><div class="tr2"><div><em>팀 이름</em><b class="tname">${x(d.name)}</b></div><div><em>팀장</em><b>${lead}</b></div></div>
 <div class="tmem"><em>팀원${mem.length?' ('+mem.length+'명)':''}</em><div class="tchips">${chips}</div></div></div>
 <div class="tsec"><i></i>사역 보고</div>`
  :`<div class="tcont"><span>팀 사역 보고서 (계속)</span><b>${x(d.name)}</b></div><div class="tsec"><i></i>사역 보고 <small>(계속)</small></div>`;
 const foot=o.foot?`<div class="tfoot"><p>위와 같이 보고합니다.</p><p class="dd">${dt}</p><p><b>로그인 교회</b>&nbsp;&nbsp;팀장 ${lead}</p></div>`:'';
 const pg=o.n>1?`<div class="pgno">${o.i+1} / ${o.n}</div>`:'';
 return `<div class="sheet tdoc">${head}<div class="tbox">${x(o.text)}</div>${foot}${pg}<img class="logo" src="${LOGO}" alt="Login Church"></div>`;
}
// 실제 쪽 모양을 한 번 그려 보고, 쪽마다 글이 들어갈 높이를 잽니다.
function teamCaps(d){
 const host=document.createElement('div');host.className='off';
 const mk=(first,foot)=>`<div class="page">${teamHTML(d,{first,i:0,n:2,text:'',foot})}</div>`;
 host.innerHTML=mk(true,false)+mk(false,false)+mk(false,true);
 document.body.appendChild(host);
 const b=host.querySelectorAll('.tbox');
 const c1=b[0].clientHeight,cn=b[1].clientHeight,cf=b[2].clientHeight,w=b[0].clientWidth;
 host.remove();
 return{c1:c1-8,cn:cn-8,fh:cn-cf,w:w-4};
}
function teamSplit(text,caps){
 const m=document.createElement('div');m.className='tbox';
 m.style.cssText='position:absolute;left:-10000px;top:0;flex:none;width:'+caps.w+'px;height:auto;min-height:0;padding:0;border:0;overflow:visible';
 document.body.appendChild(m);
 const fits=(s,h)=>{m.textContent=s;return m.scrollHeight<=h};
 const take=(s,h)=>{
  if(fits(s,h))return s.length;
  let lo=0,hi=s.length;
  while(lo<hi){const mid=(lo+hi+1)>>1;if(fits(s.slice(0,mid),h))lo=mid;else hi=mid-1}
  const b=Math.max(s.lastIndexOf('\n',lo-1),s.lastIndexOf(' ',lo-1));
  return(b>lo-60&&b>0)?b+1:lo;
 };
 const out=[];let rest=text,first=true;
 while(true){
  const cap=first?caps.c1:caps.cn;
  if(fits(rest,cap-caps.fh)){out.push(rest);break}
  let n=take(rest,cap);
  if(n>=rest.length)n=take(rest,cap-caps.fh);
  if(n<=0)n=1;
  out.push(rest.slice(0,n));rest=rest.slice(n);first=false;
 }
 m.remove();
 return out;
}
function teamPages(d){
 const text=String(d.memo||'').replace(/\r/g,'').replace(/\s+$/,'');
 const parts=teamSplit(text,teamCaps(d));
 return parts.map((s,i)=>teamHTML(d,{first:!i,i,n:parts.length,text:s,foot:i===parts.length-1}));
}
function collectTeam(){
 const n=new Date();
 return{type:'팀',y:$('#yr').value.trim(),name:$('#tn').value.trim(),leader:$('#tl').value.trim(),members:$('#tmb').value.trim(),
  memo:$('#tr').value.replace(/\r/g,'').trim(),dy:String(n.getFullYear()),dm:String(n.getMonth()+1),dd:String(n.getDate()),v:[],etc:'',sig:''};
}
function formTeam(){
 const app=$('#app');app.className='fm';const n=new Date();
 app.innerHTML=`<div class="hero"><span class="eyebrow">로그인 교회 · 연간 보고서</span>
 <h1>팀 사역 보고서</h1><div class="to">팀별로 한 번만 작성해 주세요</div>
 <div class="yr"><input id="yr" value="${n.getFullYear()}" inputmode="numeric" autocomplete="off">년도 (연간)</div>
 <p class="tip">사역보고는 길게 적으셔도 괜찮아요. 길면 출력할 때 여러 장으로 이어져 나옵니다.<br>마지막에 [양식 미리보기]로 제출될 모습을 확인할 수 있어요.</p></div>
 <section class="card"><h3><i>1</i>팀 이름</h3><div class="fld"><input id="tn" placeholder="예) 온라인환대팀" autocomplete="off"></div></section>
 <section class="card"><h3><i>2</i>조직</h3>
  <div class="fld"><b>팀장</b><input id="tl" placeholder="팀장 성함" autocomplete="off"></div>
  <div class="fld"><b>팀원</b><textarea id="tmb" class="short" placeholder="팀원 성함을 쉼표(,)나 줄바꿈으로 구분해 적어 주세요."></textarea></div></section>
 <section class="card"><h3><i>3</i>사역 보고</h3><textarea id="tr" class="tall" placeholder="올해 팀 사역 내용을 자유롭게 적어 주세요."></textarea><div class="cnt" id="cnt">0자</div></section>
 <div class="actions"><button type="button" class="ghost" id="pv">양식 미리보기</button><button type="button" class="big" id="sb">제출하기</button></div>`;
 const tr=$('#tr');
 tr.oninput=()=>{tr.style.height='auto';tr.style.height=Math.max(tr.scrollHeight+4,320)+'px';$('#cnt').textContent=tr.value.length.toLocaleString()+'자'};
 $('#pv').onclick=()=>showDraft(collectTeam());
 $('#sb').onclick=async()=>{
  const d=collectTeam();
  if(!d.name){msg('팀 이름을 입력해 주세요.');$('#tn').scrollIntoView({block:'center'});$('#tn').focus();return}
  if(JSON.stringify(d).length>44000){alert('내용이 너무 깁니다.\n사역보고를 조금 줄여 주세요. (약 3만 자 이내)');return}
  if(!d.memo&&!confirm('사역 보고 내용이 비어 있습니다.\n그대로 제출할까요?'))return;
  if(!confirm('제출하시겠습니까?'))return;
  const b=$('#sb');b.disabled=true;b.textContent='제출 중...';
  try{const r=await api({act:'submit',d});if(!r.ok)throw r.err;
   app.className='';
   app.innerHTML=`<div class="done"><div class="ck">✓</div><h2>제출되었습니다</h2><p>${x(d.name)}의 사역 보고서를 잘 받았습니다.<br>감사합니다.</p><button type="button" id="vw">제출한 양식 보기</button></div>`;
   window.scrollTo(0,0);$('#vw').onclick=()=>showDraft(d);
  }catch(er){b.disabled=false;b.textContent='제출하기';alert('제출에 실패했습니다. 잠시 후 다시 시도해 주세요.\n'+(typeof er==='string'?er:''))}
 };
}
/* ---------- 팀 보고서: 메모장처럼 복사 ---------- */
function teamText(r){
 const mem=String(r.members||'').split(/[,，、\n]+/).map(s=>s.trim()).filter(Boolean);
 return '[팀 사역 보고서] '+(r.name||'')+'\n'+(r.y||'')+'년도 (연간)\n\n'
  +'■ 팀 이름: '+(r.name||'')+'\n■ 팀장: '+(r.leader||'-')+'\n■ 팀원: '+(mem.join(', ')||'-')+'\n\n'
  +'■ 사역 보고\n'+(r.memo||'')+'\n\n'
  +'작성일: '+(r.dy||'')+'년 '+(r.dm||'')+'월 '+(r.dd||'')+'일 (로그인 교회)';
}
function notepad(rs,name){
 const text=rs.map(teamText).join('\n\n'+'─'.repeat(24)+'\n\n');
 const m=document.createElement('div');m.className='mo';
 m.innerHTML='<div class="mb"><button class="btn p" id="n1">전체 복사</button><button class="btn p" id="n2">.txt 저장</button><button class="btn" id="n3">닫기</button></div><div class="npw"><textarea id="npt" spellcheck="false"></textarea></div>';
 document.body.appendChild(m);
 const ta=$('#npt');ta.value=text;
 $('#n1').onclick=async()=>{
  try{await navigator.clipboard.writeText(ta.value)}
  catch(e){ta.focus();ta.select();try{document.execCommand('copy')}catch(_){}}
  msg('복사되었습니다. 문서에 붙여넣기(Ctrl+V) 하세요.');
 };
 $('#n2').onclick=()=>{
  const blob=new Blob(['\uFEFF'+ta.value],{type:'text/plain;charset=utf-8'});
  const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=name+'.txt';
  document.body.appendChild(a);a.click();setTimeout(()=>{URL.revokeObjectURL(a.href);a.remove()},5000);
 };
 $('#n3').onclick=()=>m.remove();
}
/* 출력·PDF 전에 글꼴과 로고를 미리 불러 둡니다 */
try{new Image().src=LOGO;document.fonts.load('700 28px "Noto Serif KR"','권사 집사 보고서');document.fonts.load('400 13px "Noto Sans KR"','가나다')}catch(e){}
/* ---------- 라우팅 ---------- */
const q=new URLSearchParams(location.search);
if(q.has('admin'))admin();else if(K[q.get('t')])form(K[q.get('t')]);else home();
function home(){
 $('#app').className='';
 $('#app').innerHTML=`<div class="home"><h2>로그인 교회 연간 보고서</h2><p>직분을 선택해 주세요.</p>
 <a class="pick" href="?t=kwon"><b>권사 보고서</b><span>당회 · 구역회 · 작성하기</span></a>
 <a class="pick" href="?t=jip"><b>집사 보고서</b><span>당회 · 작성하기</span></a>
 <a class="pick" href="?t=jang"><b>장로 보고서</b><span>당회 · 구역회 · 지방회 · 작성하기</span></a>
 <a class="pick" href="?t=team"><b>팀 사역 보고서</b><span>팀 이름 · 조직 · 사역 보고 · 작성하기</span></a></div>`;
}
/* ---------- 작성 ---------- */
function pad(){
 const c=$('#sg'),g=c.getContext('2d');g.lineWidth=3;g.lineCap='round';g.lineJoin='round';g.strokeStyle='#c0392b';
 let dn=0,has=0;
 const p=e=>{const r=c.getBoundingClientRect();return[(e.clientX-r.left)*c.width/r.width,(e.clientY-r.top)*c.height/r.height]};
 c.onpointerdown=e=>{dn=1;has=1;c.parentNode.classList.add('has');c.setPointerCapture(e.pointerId);g.beginPath();g.moveTo(...p(e));g.lineTo(...p(e));g.stroke();e.preventDefault()};
 c.onpointermove=e=>{if(dn){g.lineTo(...p(e));g.stroke()}};
 c.onpointerup=c.onpointercancel=()=>dn=0;
 $('#cl').onclick=()=>{g.clearRect(0,0,c.width,c.height);has=0;c.parentNode.classList.remove('has')};
 return()=>has?c.toDataURL('image/png'):'';
}
function formHTML(type){
 const t=T[type],L=FL[type],n=new Date();
 const ph=i=>(type==='집사'&&i===8)?'예) 온라인환대팀 / 해당없음':'예) 45';
 const row=i=>`<label class="fr"><span>${L[i]}</span><input data-i="${i}" placeholder="${ph(i)}" autocomplete="off"></label>`;
 const seg=(i,o)=>`<div class="fr"><span>${L[i]}</span><div><div class="seg">${o.map(x=>`<button type="button" data-v="${x[0]}">${x[1]}</button>`).join('')}</div><input type="hidden" data-i="${i}"></div></div>`;
 return `<div class="hero"><span class="eyebrow">로그인 교회 · 연간 보고서</span>
 <h1>${t.h}<small>${t.s}</small></h1><div class="to">${t.to}</div>
 <div class="yr"><input id="yr" value="${n.getFullYear()}" inputmode="numeric" autocomplete="off">년도 (연간)</div>
 <p class="tip">모든 칸을 편하게 적어 주세요. 해당 없으면 비워 두셔도 됩니다.<br>마지막에 [양식 미리보기]로 제출될 모습을 확인할 수 있어요.</p></div>
 <section class="card"><h3><i>1</i>영적 생활</h3>${seg(0,[['유','유'],['무','무']])}${[1,2,3,4,5,6].map(row).join('')}</section>
 <section class="card"><h3><i>2</i>의무 부담 생활</h3>${seg(7,[['O','O 이행'],['X','X 미이행']])}</section>
 <section class="card"><h3><i>3</i>교회 봉사 생활</h3>${[8,9,10,11].map(row).join('')}</section>
 <section class="card"><h3><i>4</i>기타</h3><textarea id="etc" placeholder="그 밖에 보고하실 내용이 있으면 적어 주세요."></textarea></section>
 <section class="card"><h3><i>5</i>서명</h3>
  <div class="fld"><b>작성일</b><div class="dates"><input id="dy" value="${n.getFullYear()}" inputmode="numeric">년<input id="dm" value="${n.getMonth()+1}" inputmode="numeric">월<input id="dd" value="${n.getDate()}" inputmode="numeric">일</div></div>
  <div class="fld"><b>${type} 성함</b><input id="nm" placeholder="성함을 입력해 주세요" autocomplete="name"></div>
  <div class="fld"><b>서명 (인)</b><div class="sgw"><canvas id="sg" width="480" height="180"></canvas><span class="sgph">사인을 입력해 주세요</span></div><button type="button" class="clr" id="cl">다시 쓰기</button></div>
 </section>
 <div class="actions"><button type="button" class="ghost" id="pv">양식 미리보기</button><button type="button" class="big" id="sb">제출하기</button></div>`;
}
function collect(type,sig){
 return{type,y:$('#yr').value.trim(),name:$('#nm').value.trim(),dy:$('#dy').value.trim(),dm:$('#dm').value.trim(),dd:$('#dd').value.trim(),
  v:[...Array(12)].map((_,i)=>document.querySelector(`[data-i="${i}"]`).value.trim()),etc:$('#etc').value.trim(),sig:sig()};
}
function showDraft(d){
 const m=document.createElement('div');m.className='mo';
 m.innerHTML=`<div class="mb"><button class="btn p" id="pvc">닫기</button></div>${pages([d])}`;
 document.body.appendChild(m);fixDiag(m);
 const z=Math.min(1,(window.innerWidth-20)/794);
 m.querySelectorAll('.page').forEach(p=>{p.style.zoom=z});
 $('#pvc').onclick=()=>m.remove();
}
function form(type){
 if(type==='팀')return formTeam();
 const app=$('#app');app.className='fm';
 app.innerHTML=formHTML(type);
 const sig=pad();
 app.querySelectorAll('.seg').forEach(s=>s.onclick=e=>{
  const b=e.target.closest('button');if(!b)return;
  const h=s.parentNode.querySelector('input'),on=b.classList.contains('on');
  s.querySelectorAll('button').forEach(x=>x.classList.remove('on'));
  if(on)h.value='';else{b.classList.add('on');h.value=b.dataset.v}
 });
 $('#pv').onclick=()=>showDraft(collect(type,sig));
 $('#sb').onclick=async()=>{
  const d=collect(type,sig);
  if(!d.name){msg('성함을 입력해 주세요.');$('#nm').scrollIntoView({block:'center'});$('#nm').focus();return}
  if(!d.sig&&!confirm('서명(인)이 비어 있습니다.\n그대로 제출할까요?'))return;
  if(!confirm('제출하시겠습니까?'))return;
  const b=$('#sb');b.disabled=true;b.textContent='제출 중...';
  try{const r=await api({act:'submit',d});if(!r.ok)throw r.err;
   app.className='';
   app.innerHTML=`<div class="done"><div class="ck">✓</div><h2>제출되었습니다</h2><p>${x(d.name)} ${type}님, 보고서를 잘 받았습니다.<br>감사합니다.</p><button type="button" id="vw">제출한 양식 보기</button></div>`;
   window.scrollTo(0,0);$('#vw').onclick=()=>showDraft(d);
  }catch(er){b.disabled=false;b.textContent='제출하기';alert('제출에 실패했습니다. 잠시 후 다시 시도해 주세요.\n'+(typeof er==='string'?er:''))}
 };
}
/* ---------- 관리자 ---------- */
let PW='',ROWS=[];
function admin(){
 $('#app').innerHTML=`<div class="lg"><h3 style="margin:0">관리자 로그인</h3><input id="pw" type="password" placeholder="비밀번호" autocomplete="current-password"><button class="btn p" id="go" style="width:100%;padding:11px">들어가기</button></div>`;
 const go=async()=>{PW=$('#pw').value;if(await load())list()};
 $('#go').onclick=go;$('#pw').onkeydown=e=>{if(e.key==='Enter')go()};
}
async function load(){
 try{const r=await api({act:'list',pw:PW});if(!r.ok){alert(r.err||'오류');return false}ROWS=r.rows.map(o=>({...o.d,id:o.id,ts:o.ts}));return true}
 catch(e){alert('서버에 연결할 수 없습니다. API 주소를 확인해 주세요.');return false}
}
function list(){
 const ys=[...new Set(ROWS.map(r=>r.y))].sort().reverse();
 $('#app').className='';
 $('#app').innerHTML=`<div class="adm"><h2>연간 보고서 관리</h2>
 <div class="bar"><select id="fy"><option value="">전체 연도</option>${ys.map(y=>`<option>${x(y)}</option>`).join('')}</select>
 <select id="ft"><option value="">전체 직분</option><option>권사</option><option>집사</option><option>장로</option><option>팀</option></select>
 <input id="fq" placeholder="이름 검색"><button class="btn" id="rf">새로고침</button><span id="cnt" style="margin-left:auto"></span></div>
 <div class="bar"><button class="btn p" id="bp">선택 PDF 다운로드</button><button class="btn p" id="bpr">선택 출력</button><button class="btn d" id="bd">선택 삭제</button><button class="btn" id="bt">선택 팀 보고서 텍스트</button></div>
 <div class="tb-w"><table class="tb"><thead><tr><th><input type="checkbox" id="ca"></th><th>연도</th><th>직분</th><th>이름</th><th>제출일시</th><th></th></tr></thead><tbody id="tb"></tbody></table></div></div>`;
 const draw=()=>{
  const fy=$('#fy').value,ft=$('#ft').value,fq=$('#fq').value.trim();
  const rs=ROWS.filter(r=>(!fy||r.y===fy)&&(!ft||r.type===ft)&&(!fq||(r.name||'').includes(fq)));
  $('#cnt').textContent=rs.length+'건';
  $('#tb').innerHTML=rs.length?rs.map(r=>`<tr data-id="${x(r.id)}"><td><input type="checkbox" class="ck" value="${x(r.id)}"></td><td>${x(r.y)}</td><td><span class="chip">${r.type}</span></td><td>${x(r.name)}</td><td>${x(r.ts)}</td>
  <td class="a">${r.type==='팀'?'<button class="btn" data-a="t">텍스트</button>':''}<button class="btn" data-a="v">보기</button><button class="btn" data-a="p">PDF</button><button class="btn" data-a="r">출력</button><button class="btn d" data-a="d">삭제</button></td></tr>`).join(''):'<tr><td colspan="6" style="text-align:center;color:#778;padding:30px">제출된 보고서가 없습니다.</td></tr>';
  $('#ca').checked=false;
 };
 ['fy','ft'].forEach(i=>$('#'+i).onchange=draw);$('#fq').oninput=draw;
 $('#rf').onclick=async()=>{if(await load()){list()}};
 $('#ca').onchange=e=>document.querySelectorAll('.ck').forEach(c=>c.checked=e.target.checked);
 const pick=()=>[...document.querySelectorAll('.ck:checked')].map(c=>ROWS.find(r=>r.id===c.value));
 const need=l=>l.length?l:(msg('목록에서 먼저 선택해 주세요.'),null);
 $('#bp').onclick=()=>{const l=need(pick());l&&pdf(l,`${l[0].y}_보고서_${l.length}건`)};
 $('#bpr').onclick=()=>{const l=need(pick());l&&prt(l)};
 $('#bd').onclick=()=>{const l=need(pick());l&&del(l)};
 $('#bt').onclick=()=>{const l=need(pick());if(!l)return;const ts=l.filter(r=>r.type==='팀');if(!ts.length){msg('선택한 항목에 팀 보고서가 없습니다.');return}notepad(ts,`${ts[0].y}_팀사역보고_${ts.length}건`)};
 $('#tb').onclick=e=>{const b=e.target.closest('button');if(!b)return;const r=ROWS.find(o=>o.id===b.closest('tr').dataset.id);
  ({v:()=>view(r),p:()=>pdf([r],fn(r)),r:()=>prt([r]),d:()=>del([r]),t:()=>notepad([r],`${r.y}_팀사역보고_${(r.name||'').replace(/[\\/:*?"<>|]/g,'')}`)})[b.dataset.a]()};
 draw();
}
const fn=r=>`${r.y}_${r.type}보고서_${(r.name||'').replace(/[\\/:*?"<>|]/g,'')}`;
function view(r){
 const m=document.createElement('div');m.className='mo';
 m.innerHTML=`<div class="mb"><button class="btn p" id="m1">PDF 다운로드</button><button class="btn p" id="m2">출력</button><button class="btn" id="m3">닫기</button></div>${pages([r])}`;
 document.body.appendChild(m);fixDiag(m);
 $('#m1').onclick=()=>pdf([r],fn(r));$('#m2').onclick=()=>prt([r]);$('#m3').onclick=()=>m.remove();
}
function fixDiag(root){
 root.querySelectorAll('.dg').forEach(td=>{
  const r=td.getBoundingClientRect();if(!r.width)return;
  td.style.setProperty('--len',Math.hypot(r.width,r.height)+'px');
  td.style.setProperty('--ang',(Math.atan2(r.height,r.width)*180/Math.PI)+'deg');
 });
}
// 보기 화면과 똑같은 보고서 쪽을 한 장씩 이미지로 만듭니다. (PDF와 출력이 모두 이 이미지를 사용)
async function snap(l,prog){
 const wrap=document.createElement('div');wrap.className='off';
 const h=document.createElement('div');wrap.appendChild(h);document.body.appendChild(wrap);
 const out=[];
 try{
  await document.fonts.ready;
  h.innerHTML=pages(l);
  await Promise.all([...h.querySelectorAll('img')].map(i=>i.decode?i.decode().catch(()=>0):0));
  fixDiag(h);
  const els=h.querySelectorAll('.page');
  for(let i=0;i<els.length;i++){
   if(prog)prog(i+1,els.length);
   const c=await html2canvas(els[i],{scale:2,backgroundColor:'#fff',useCORS:true,logging:false});
   out.push(c.toDataURL('image/jpeg',.95));
  }
 }finally{wrap.remove()}
 return out;
}
async function pdf(l,name){
 try{
  const imgs=await snap(l,(i,n)=>msg('PDF를 만드는 중입니다... '+i+'/'+n));
  const doc=new window.jspdf.jsPDF({unit:'mm',format:'a4',orientation:'portrait',compress:true});
  imgs.forEach((u,i)=>{if(i)doc.addPage();doc.addImage(u,'JPEG',0,0,210,297,undefined,'FAST')});
  const blob=doc.output('blob');
  const a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download=name+'.pdf';
  document.body.appendChild(a);a.click();
  setTimeout(()=>{URL.revokeObjectURL(a.href);a.remove()},8000);
  msg('PDF가 저장되었습니다.');
 }catch(e){alert('PDF 생성에 실패했습니다.\n'+((e&&e.message)||e))}
}
async function prt(l){
 // 새 창은 클릭 직후에 바로 열어야 사파리·웨일에서 막히지 않습니다.
 const w=window.open('','_blank');
 if(!w){alert('팝업이 차단되었습니다.\n팝업을 허용한 뒤 다시 눌러 주세요.');return}
 w.document.write('<p style="font:16px sans-serif;padding:24px">출력할 보고서를 준비하는 중입니다...</p>');
 try{
  const imgs=await snap(l,(i,n)=>msg('출력 준비 중... '+i+'/'+n));
  w.document.open();
  w.document.write('<!DOCTYPE html><html lang="ko"><head><meta charset="utf-8"><title>연간 보고서</title><style>@page{size:A4;margin:0}html,body{margin:0;padding:0;background:#fff}img{display:block;width:210mm;height:auto;page-break-after:always;break-after:page}img:last-child{page-break-after:auto;break-after:auto}@media screen{body{background:#777}img{margin:10px auto;box-shadow:0 0 8px #000}}</style></head><body>'+imgs.map(u=>'<img src="'+u+'">').join('')+'</body></html>');
  w.document.close();
  await new Promise(r=>{const t=setTimeout(r,10000);w.addEventListener('load',()=>{clearTimeout(t);r()})});
  setTimeout(()=>{w.focus();w.print()},300);
 }catch(e){try{w.close()}catch(_){}alert('출력 준비에 실패했습니다.\n'+((e&&e.message)||e))}
}
async function del(l){
 if(!confirm(`선택한 ${l.length}건을 삭제할까요?\n삭제하면 되돌릴 수 없습니다.`))return;
 try{const r=await api({act:'delete',pw:PW,ids:l.map(o=>o.id)});if(!r.ok)throw r.err;
  document.querySelectorAll('.mo').forEach(m=>m.remove());
  if(await load()){list();msg('삭제되었습니다.')}}
 catch(e){alert('삭제에 실패했습니다.')}
}
</script></body></html>
