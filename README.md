<!DOCTYPE html>
<html><head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Playfair+Display:wght@700&display=swap" rel="stylesheet">
<style>
*{box-sizing:border-box}body{font-family:Tahoma,Arial;margin:0;background:#c0c0c0;font-size:13px}button{padding:10px 16px;border:1px solid #888;background:#e8e8e8;cursor:pointer;font-weight:bold}input,select{padding:6px;border:1px solid #888;font-size:13px}.topBar{background:#404040;padding:6px;display:flex;gap:6px;align-items:center;flex-wrap:wrap}.topBar b{background:#e8e8e8;padding:10px 16px;border:1px solid #888;font-size:18px}.main{display:flex;gap:8px;padding:8px}.left{flex:1}.right{width:380px;background:#c0c0c0;border:2px solid #888}.card{background:#c0c0c0;border:2px solid #888;padding:8px;margin-bottom:8px}
.billBox{background:#fff;border:3px solid #1a7a3a;padding:12px;max-width:800px;margin:0 auto}
.billHead2{position:relative;background:#e8f5e9;border:4px double #1a7a3a;padding:18px 10px 12px;text-align:center;font-family:Tahoma,Arial}
.billHead2 h1{background:none!important;-webkit-text-fill-color:#E65100!important;color:#E65100!important;font-weight:bold!important;font-size:18px!important;letter-spacing:3px!important;text-shadow:none!important;filter:none!important;margin:2px 0;font-family:'Playfair Display',serif;line-height:1.2;text-transform:uppercase}
.billHead2 .sub{font-family:'Playfair Display',serif;font-size:13px;letter-spacing:1px;color:#333;margin:2px 0}
.billHead2 .addr{font-size:12px;color:#444;margin:2px 0}
.billHead2 .cell{color:#c62828;font-weight:bold;font-size:14px;letter-spacing:1px;margin:2px 0}
.billHead2 .cash{font-family:'Playfair Display',serif;font-size:11px;letter-spacing:4px;color:#1a7a3a;margin-top:6px}
.billHead2 .advance{font-family:'Playfair Display',serif;font-size:16px;letter-spacing:2px;color:#1a7a3a;font-weight:bold;margin-top:6px}
.billHead2 .fresh{font-family:'Playfair Display',serif;font-size:18px;letter-spacing:3px;color:#1a7a3a;font-weight:bold;margin-top:6px}
.billMeta{display:flex;justify-content:space-between;align-items:flex-start;margin:10px 0;border-bottom:1px dotted #888;padding-bottom:6px;width:100%}
.metaLeft{text-align:left;flex:1;min-width:0}
.metaRight{text-align:right;display:flex;flex-direction:column;gap:2px;align-items:flex-end;flex-shrink:0}
.dateRow,.noRow{text-align:right;white-space:nowrap}
.billMeta input{border:none;border-bottom:1px dotted #888;background:transparent}
.billTable{width:100%;border-collapse:collapse;table-layout:fixed;flex:none}
.billTable th,.billTable td{border:1px solid #1a7a3a;padding:6px 8px;font-weight:bold;color:#000;text-align:center;line-height:1.3;white-space:normal;word-break:break-word;overflow-wrap:break-word;font-size:15px}
.billTable th:nth-child(1){width:12%}
.billTable th:nth-child(2){width:28%}
.billTable th:nth-child(3){width:18%}
.billTable th:nth-child(4){width:10%}
.billTable th:nth-child(5){width:14%}
.billTable th:nth-child(6){width:18%}
.billTable th{background:#1a237e;color:#fff;font-weight:bold}
.billTable td:nth-child(1),.billTable td:nth-child(2),.billTable td:nth-child(3),.billTable td:nth-child(4),.billTable td:nth-child(5),.billTable td:nth-child(6){background:#fff2cc!important;-webkit-print-color-adjust:exact!important;print-color-adjust:exact!important}
.billTable td input{width:100%;min-width:0;border:none;padding:4px;font-weight:bold;color:#000;font-size:15px;background:transparent;text-align:center;line-height:1.3}
.billTable td:nth-child(5),.billTable td:nth-child(6){white-space:nowrap}
.billTable tr{height:auto}
.addBtn{background:#1a237e;color:#fff;width:100%;margin-top:8px;padding:12px;font-size:16px}
.histList{background:#fff;border:1px solid #888;height:300px;overflow:auto}
.histItem{padding:10px;border-bottom:1px solid #ccc;cursor:pointer;display:flex;justify-content:space-between;align-items:center}
.histItem:hover{background:#e8f5e9}
.histItem .editBtn{background:#1a237e;color:#fff;border:none;padding:6px 10px;border-radius:4px;font-weight:bold;cursor:pointer}
.dateBar{background:#217346;color:#fff;padding:8px;display:flex;gap:8px;flex-wrap:wrap;align-items:center}.dateBar button{background:#fff;color:#217346}
.custBar{background:#1a237e;color:#fff;padding:8px;display:flex;gap:8px;align-items:center;flex-wrap:wrap}.custBar input{background:#fff}
.partBox{background:#fff;border:3px solid #c62828;padding:12px;margin:8px}.partTable{width:100%;border-collapse:collapse}.partTable th,.partTable td{border:1px solid #888;padding:8px;font-size:14px}.supHeader{background:#e8e8e8;border:2px solid #888;padding:8px;margin-bottom:8px;font-weight:bold}
.backupBox{background:#fff;border:2px solid #217346;padding:8px;margin:8px}
.comBox{background:#fff3cd;border:2px solid #c62828;padding:10px;margin:8px}
.prevBox{background:#e8f5e9;border:2px solid #217346;padding:8px;margin:8px;font-size:13px}
.varavuBox{background:#e8f5e9;border:2px solid #217346;padding:10px;margin:8px}
.masterBox{background:#fff;border:2px dashed #c62828;padding:8px;margin:8px;display:none}
@page{size:A4 portrait;margin:0}
@media print{
body{background:#fff!important;margin:0!important;padding:0!important}
.topBar,.right,.dateBar,.custBar,.noPrint,.addBtn,.comBox,.printHide,.prevBox,.varavuBox,.masterBox{display:none!important}
#printDate,#pbnoText{display:inline!important;font-weight:bold!important}
.metaRight{display:flex!important}
.main{padding:0!important;display:block!important}
.left{width:100%!important}
.card{border:none!important;padding:0!important;margin:0!important}
.billBox{border:3px solid #1a7a3a!important;width:210mm!important;min-height:297mm!important;max-width:210mm!important;margin:0 auto!important;padding:10mm 8mm!important;page-break-inside:avoid!important;break-inside:avoid!important;display:block!important;box-sizing:border-box!important}
.billBox,.billBox *{font-weight:bold!important}
.billHead2{text-align:center!important;background:#e8f5e9!important;-webkit-print-color-adjust:exact!important;print-color-adjust:exact!important;padding:16px 10px 12px!important}
.billHead2 h1{background:none!important;-webkit-text-fill-color:#E65100!important;color:#E65100!important;font-weight:bold!important;font-size:20px!important;text-shadow:none!important;filter:none!important;letter-spacing:3px!important;font-family:'Playfair Display',serif!important;text-transform:uppercase!important}
.billHead2 .fresh{font-size:20px!important}
.billHead2 .advance{font-size:18px!important}
.billHead2 .sub{font-size:13px!important}
.billHead2 .addr{font-size:12px!important}
.billHead2 .cell{font-size:14px!important}
.billHead2 .cash{font-size:11px!important}
.billMeta{display:flex!important;justify-content:space-between!important;align-items:flex-start!important;width:100%!important;font-size:15px!important;padding:8px 0!important}
.metaLeft{text-align:left!important;flex:1!important;min-width:0!important}
.billTable{width:100%!important;table-layout:fixed!important;page-break-inside:avoid!important;break-inside:avoid!important;flex:none!important;height:auto!important}
.billTable th,.billTable td{padding:6px 8px!important;font-size:15px!important;text-align:center!important;line-height:1.3!important;white-space:normal!important;word-break:break-word!important;overflow-wrap:break-word!important;font-weight:bold!important}
.billTable th:nth-child(1){width:12%!important}
.billTable th:nth-child(2),.billTable td:nth-child(2){width:28%!important}
.billTable th:nth-child(3){width:18%!important}
.billTable th:nth-child(4){width:10%!important}
.billTable th:nth-child(5){width:14%!important}
.billTable th:nth-child(6){width:18%!important}
.billTable td:nth-child(5),.billTable td:nth-child(6){white-space:nowrap!important}
.billTable td:nth-child(1),.billTable td:nth-child(2),.billTable td:nth-child(3),.billTable td:nth-child(4),.billTable td:nth-child(5),.billTable td:nth-child(6){background:#fff2cc!important;-webkit-print-color-adjust:exact!important;print-color-adjust:exact!important}
.billTable td input{font-size:15px!important;text-align:center!important;width:100%!important;min-width:0!important;padding:4px!important;line-height:1.3!important;font-weight:bold!important}
.billTable tr{page-break-inside:avoid!important;break-inside:avoid!important;height:auto!important;min-height:0!important}
.billTable th{background:#1a237e!important;color:#fff!important;-webkit-print-color-adjust:exact!important;print-color-adjust:exact!important}
input,select{border:none!important;background:transparent!important;font-size:15px!important;font-weight:bold!important}
#pname,#partySelect,#districtInput,#pdate,#pbno{display:none!important}
#partyTamilDisplay{display:block!important;text-align:left!important;font-size:15px!important;font-weight:bold!important;color:#000!important}
#paymentInfo{display:block!important;background:#e8f5e9!important;-webkit-print-color-adjust:exact!important;print-color-adjust:exact!important}
.noPrint,.billTable th:last-child,.billTable td:last-child{display:none!important}
}
</style></head><body>
<div class="printHide" style="background:#e8e8e8;padding:4px;border-bottom:1px solid #888">CT Vegetables Cash Bill - Full Version</div>
<div class="dateBar"><b>Date:</b><input id="viewDate" type="date" onchange="renderHistory()"><button onclick="showYesterday()">Yesterday</button><button onclick="showToday()">Today</button><button onclick="showAll()">All</button><span id="dateInfo"></span></div>
<div class="custBar"><b>Party Name:</b><input id="filterCust" style="flex:1" placeholder="Rama / RVS / SA / SRT" oninput="renderHistory()"><button onclick="clearCustFilter()" style="background:#fff;color:#1a237e">Clear</button><span id="custInfo"></span></div>
<div class="topBar"><b>Cash Bill</b><button onclick="addRow()" style="background:#1a237e;color:#fff">+ Add Row</button><button onclick="savePur()">Save</button><button onclick="printPur()" style="background:#c62828;color:#fff">Print</button><button onclick="downloadPDF()" style="background:#217346;color:#fff">PDF Bill</button><button onclick="newCash()">NewCash</button><button onclick="findPur()">Find</button><button onclick="cancelPur()">Cancel</button><button onclick="exitPur()">Exit</button></div>
<div class="main">
<div class="left">
<div class="comBox noPrint">
<b>Com/Cooly Option:</b>
<select id="comOption" onchange="calcPur()"><option value="yes">YES - Com/Cooly 55 Add Aagum</option><option value="no">NO - Com/Cooly Add Aagathu</option></select>
<span>Per Bag: Coolie 25 + Commission 30 = 55</span>
</div>
<div class="prevBox noPrint" id="prevBox">Party Name Type Panna - Previous Amount Manual Type Pannunga</div>
<div class="varavuBox noPrint" id="varavuBox">
<b>Party Panam Kudutha - Varavu:</b><br>
Received Amount: <input id="receivedAmt" type="number" value="0" oninput="calcPur()" style="width:150px">
Date: <input id="payDate" type="date" style="width:140px" oninput="calcPur()">
Mode: <select id="payType" onchange="calcPur()"><option>Cash</option><option>GPay</option><option>Cash/GPay</option></select>
<button onclick="saveVaravu()" style="background:#217346;color:#fff">Save Varavu</button>
<span id="varavuInfo" style="color:#217346;font-weight:bold"></span>
<div id="varavuRemaining" style="margin-top:6px;font-weight:bold;color:#c62828"></div>
</div>
<div class="masterBox noPrint" id="masterBox">
<b>Master - Manual Party Set Pannu:</b><br>
Party Name: <input id="masterParty" placeholder="Ex: SRT / Rama" style="width:150px">
District: <input id="masterDistrict" placeholder="Ex: Erode / Salem" style="width:150px">
<button onclick="saveMaster()" style="background:#c62828;color:#fff">Save Master</button>
<span id="masterInfo" style="color:#217346;font-weight:bold"></span>
</div>
<div class="card">
<div class="billBox" id="printArea">
<div class="billHead2">
<div style="position:absolute;top:0;left:0;right:0;height:12px;background:repeating-linear-gradient(45deg,#1a7a3a 0 10px,#fff 10px 20px);opacity:0.15"></div>
<div style="position:absolute;bottom:0;left:0;right:0;height:12px;background:repeating-linear-gradient(45deg,#1a7a3a 0 10px,#fff 10px 20px);opacity:0.15"></div>
<div class="cash">CASH BILL</div>
<h1>CT Vegetables</h1>
<p class="sub"><b>Potato, Cabbage and Vegetable Commission Agent</b></p>
<p class="fresh">FRESH OOTY VEGETABLE</p>
<p class="addr">New Market, Annur Road, Mettupalayam - 641 301</p>
<p class="cell">Cell: 94432 54537</p>
<div class="advance">ADVANCE MODEL - TEXT FORMAT</div>
</div>
<div class="billMeta">
<div class="metaLeft">
<span id="partyTamilDisplay" style="font-weight:bold;color:#1a237e;font-size:15px"></span>
<input id="pname" style="width:160px" placeholder="GS / SRT" oninput="autoPrevBal()" onblur="autoPrevBal()">
<select id="partySelect" onchange="setParty()" style="margin-left:4px">
<option value="">-- Party Select --</option>
<option value="SRT">SRT</option>
<option value="MASTER">Master - Manual</option>
</select>
<input id="districtInput" style="width:130px;margin-left:4px" placeholder="District - Ex: Erode" oninput="setDistrict()" onblur="autoPrevBal()">
</div>
<div class="metaRight">
<div class="dateRow">Date <input id="pdate" type="date" style="width:140px" onchange="autoPrevBal()"><span id="printDate" style="display:none;font-weight:bold"></span></div>
<div class="noRow">No. <input id="pbno" style="width:80px;color:red;font-weight:bold" readonly><span id="pbnoText" style="display:none;font-weight:bold"></span></div>
</div>
</div>
<table class="billTable"><thead><tr><th>Rate</th><th>Particulars</th><th>Weight</th><th>Bags</th><th>Total Wt</th><th>Amount</th><th class="noPrint">X</th></tr></thead><tbody id="pitems"></tbody><tfoot><tr style="background:#e0e0e0;font-weight:bold"><td colspan="2">TOTAL</td><td></td><td id="footBags">0</td><td id="footWeight">0</td><td id="footAmt">0.00</td><td class="noPrint"></td></tr><tr style="background:#e0e0e0"><td colspan="2">Com/Cooly</td><td colspan="3" id="comInfo" style="text-align:right"></td><td id="comAmt">0.00</td><td class="noPrint"></td></tr><tr style="background:#e0e0e0;font-weight:bold"><td colspan="2">Bill Amt</td><td colspan="3"></td><td id="billAmt">0.00</td><td class="noPrint"></td></tr><tr style="background:#e0e0e0"><td colspan="2">Prev Balance</td><td colspan="3" id="prevInfo" style="text-align:right;font-size:12px"></td><td><input id="prevBal" type="number" value="0" oninput="calcPur()" style="width:100%;border:1px dotted #888"></td><td class="noPrint"></td></tr><tr style="background:#e0e0e0;font-weight:bold;color:#c62828"><td colspan="2">Net Balance</td><td colspan="3"></td><td id="netBal">0.00</td><td class="noPrint"></td></tr></tfoot></table>
<button class="addBtn noPrint" onclick="addRow()">+ Add Row</button>
<div id="paymentInfo" style="margin-top:10px;padding:8px;border:2px solid #217346;background:#e8f5e9;text-align:center;font-weight:bold;font-size:15px;display:none"></div>
<div style="margin-top:12px;font-size:12px;text-align:center;border-top:1px solid #1a7a3a;padding-top:6px">Thank you! — Goods once sold will not be taken back. Subject to Mettupalayam Jurisdiction.</div>
<div style="margin-top:6px;display:flex;justify-content:space-between;font-size:12px"><span>Signature</span><span>For CT Vegetables</span></div>
<div style="margin-top:8px;font-size:11px;color:#666">Computer Generated Bill</div>
</div>
</div>
</div>
<div class="right noPrint"><div style="background:#404040;color:#fff;padding:6px">Old Datas - One Year Store</div><div class="partBox"><div class="supHeader" id="supHeader">Party: - | Date: -</div><h3>Particulars - Party Oda Purchase Matum</h3><div id="partContent">Party + Date Type Pannu - Rama Oda Purchase Matum Varum</div></div><div class="backupBox"><h3>Backup</h3><button onclick="exportData()" style="width:100%;background:#217346;color:#fff">Export Backup (Download)</button><button onclick="importData()" style="width:100%;margin-top:4px;background:#1a237e;color:#fff">Import Backup (Restore)</button><button onclick="autoBackup()" style="width:100%;margin-top:4px">Auto Backup Now</button><div id="backupInfo" style="font-size:12px;margin-top:6px;color:#217346"></div></div><div class="histList" id="histList"></div></div>
</div>
<div style="background:#e8e8e8;padding:6px;display:flex;justify-content:space-between" class="noPrint"><span id="saveStatus"></span><span id="clock"></span></div>
<script>
let purData=JSON.parse(localStorage.getItem('purData')||'[]');
let masterData=JSON.parse(localStorage.getItem('masterData')||'[]');
let currentId=null,viewMode='all';
let currentDistrict='';
function saveLS(){localStorage.setItem('purData',JSON.stringify(purData));document.getElementById('saveStatus').innerText='Saved '+new Date().toLocaleTimeString()}
function todayStr(){return new Date().toISOString().split('T')[0]}
function fmtDate(d){if(!d)return'';let p=d.split('-');return p[2]+'-'+p[1]+'-'+p[0]}
function setClock(){document.getElementById('clock').innerText=new Date().toLocaleString()}
setInterval(setClock,1000);setClock();
function setParty(){
let v=document.getElementById('partySelect').value;
let box=document.getElementById('masterBox');
if(v==='MASTER'){box.style.display='block';return}
box.style.display='none';
if(v){document.getElementById('pname').value=v;autoPrevBal()}
}
function setDistrict(){
currentDistrict=document.getElementById('districtInput').value.trim();
autoPrevBal();
}
function saveMaster(){
let p=document.getElementById('masterParty').value.trim();
let d=document.getElementById('masterDistrict').value.trim();
if(!p||!d){alert('Party + District Type Pannu');return}
let exists=masterData.find(x=>x.party.toLowerCase()===p.toLowerCase()&&x.district.toLowerCase()===d.toLowerCase());
if(!exists){masterData.push({party:p,district:d});localStorage.setItem('masterData',JSON.stringify(masterData))}
document.getElementById('pname').value=p;
document.getElementById('districtInput').value=d;
currentDistrict=d;
document.getElementById('masterInfo').innerText='Saved: '+p+' - '+d;
autoPrevBal();
}
function saveVaravu(){
let rec=parseFloat(document.getElementById('receivedAmt').value)||0;
let net=parseFloat(document.getElementById('netBal').innerText)||0;
let rem=net-rec;
document.getElementById('varavuInfo').innerText='Saved: Rs.'+rec.toFixed(2);
document.getElementById('varavuRemaining').innerText='Remaining Balance: Rs.'+rem.toFixed(2);
calcPur();
}
function updatePaymentInfo(){
let rec=parseFloat(document.getElementById('receivedAmt').value)||0;
let payType=document.getElementById('payType')?document.getElementById('payType').value:'Cash';
let payDate=document.getElementById('payDate')?document.getElementById('payDate').value:todayStr();
let el=document.getElementById('paymentInfo');
if(rec>0){
let p=payDate.split('-');
let d=p[2]+'/'+p[1]+'/'+p[0];
el.innerText=d+' - Rs.'+rec.toFixed(2)+' - '+payType;
el.style.display='block';
}else{
el.style.display='none';
}
}
function addRow(rate='',part='',wt='',bags=''){
let tb=document.getElementById('pitems');
let tr=document.createElement('tr');
tr.innerHTML=`<td><input type="number" value="${rate}" oninput="calcPur()"></td>
<td><input value="${part}" oninput="calcPur()"></td>
<td><input type="text" value="${wt}" placeholder="77,78,89" oninput="calcPur()"></td>
<td><input type="number" value="${bags}" oninput="calcPur()"></td>
<td class="tw">0</td><td class="amt">0.00</td>
<td class="noPrint"><button onclick="this.parentElement.parentElement.remove();calcPur()" style="background:red;color:#fff">X</button></td>`;
tb.appendChild(tr);calcPur()
}
function calcPur(){
let total=0,totalBags=0,totalWt=0;
document.querySelectorAll('#pitems tr').forEach(r=>{
let rate=parseFloat(r.cells[0].firstChild.value)||0;
let wtRaw=(r.cells[2].firstChild.value||'').trim();
let bagsInput=parseFloat(r.cells[3].firstChild.value)||0;
let tw=0;let bags=0;
if(wtRaw.includes(',')){
let parts=wtRaw.split(',').map(v=>parseFloat(v)||0).filter(v=>v>0);
tw=parts.reduce((s,v)=>s+v,0);
bags=parts.length;
r.cells[3].firstChild.value=bags;
}else if(wtRaw){
let wt=parseFloat(wtRaw)||0;
bags=bagsInput>0?bagsInput:1;
if(bagsInput===0) r.cells[3].firstChild.value=1;
tw=wt*bags;
}else{
bags=bagsInput;
tw=0;
}
r.cells[4].innerText=tw.toFixed(2);
let amt=rate*tw;
r.cells[5].innerText=amt.toFixed(2);
total+=amt;totalBags+=bags;totalWt+=tw
});
document.getElementById('footBags').innerText=totalBags;
document.getElementById('footWeight').innerText=totalWt.toFixed(2);
document.getElementById('footAmt').innerText=total.toFixed(2);
let comOpt=document.getElementById('comOption').value;
let comAmt=0;
if(comOpt==='yes'){comAmt=totalBags*55;document.getElementById('comInfo').innerText=totalBags+' Bags x 55 = '+comAmt.toFixed(2)}else{document.getElementById('comInfo').innerText='Com/Cooly NO'}
document.getElementById('comAmt').innerText=comAmt.toFixed(2);
let billAmt=total+comAmt;
document.getElementById('billAmt').innerText=billAmt.toFixed(2);
let prev=parseFloat(document.getElementById('prevBal').value)||0;
let net=billAmt+prev;
document.getElementById('netBal').innerText=net.toFixed(2);
let rec=parseFloat(document.getElementById('receivedAmt').value)||0;
let rem=net-rec;
let remEl=document.getElementById('varavuRemaining');
if(remEl) remEl.innerText='Remaining Balance: Rs.'+rem.toFixed(2);
updatePaymentInfo();
}
function autoPrevBal(){
let name=document.getElementById('pname').value.trim();
let box=document.getElementById('prevBox');
let tamilDisplay=document.getElementById('partyTamilDisplay');
let selDate=document.getElementById('pdate').value;
if(!name){box.innerHTML='Party Name Type Panna - Previous Amount Manual Type Pannunga';document.getElementById('prevInfo').innerText='';if(tamilDisplay)tamilDisplay.innerText='';return}
let tamilName = name.toLowerCase().includes('திரு') ? name : 'திரு ' + name + ' அவர்கள்';
if(currentDistrict) tamilName += ' - ' + currentDistrict;
if(tamilDisplay) tamilDisplay.innerText = tamilName;
let fullName = currentDistrict ? name+' - '+currentDistrict : name;
let all=purData.filter(p=>p.name.toLowerCase()===fullName.toLowerCase()||p.name.toLowerCase()===name.toLowerCase());
if(currentId) all=all.filter(p=>p.id!==currentId);
let filtered = selDate ? all.filter(p=>p.date < selDate) : all;
filtered.sort((a,b)=>new Date(a.date)-new Date(b.date));
let prevTotal=0;
filtered.forEach(p=>{
let rem = p.remainingBal !== undefined && p.remainingBal !== '' ? parseFloat(p.remainingBal) : ((parseFloat(p.netBal)||0)-(parseFloat(p.receivedAmt)||0));
prevTotal += rem;
});
let lastDate=filtered.length?filtered[filtered.length-1].date:'';
let sameDateBills = selDate ? all.filter(p=>p.date===selDate) : [];
document.getElementById('prevBal').value=prevTotal.toFixed(2);
document.getElementById('prevInfo').innerText='Prev Total: '+prevTotal.toFixed(2)+' ('+filtered.length+' bills)';
box.innerHTML='<b>'+fullName.toUpperCase()+' - Date: '+fmtDate(selDate)+' - Prev Balance: Rs. '+prevTotal.toFixed(2)+'</b> ('+filtered.length+' old bills, '+sameDateBills.length+' bills on '+fmtDate(selDate)+', Last: '+fmtDate(lastDate)+')';
calcPur();renderParticulars()
}
function renderParticulars(){let name=document.getElementById('pname').value.trim();let date=document.getElementById('pdate').value;let hdr=document.getElementById('supHeader');let cont=document.getElementById('partContent');if(!name||!date){hdr.innerText='Party: - | Date: -';cont.innerHTML='Party + Date Type Pannu - Rama Oda Purchase Matum Varum';return}let fullName=currentDistrict?name+' - '+currentDistrict:name;hdr.innerText='Party: '+fullName+' | Date: '+fmtDate(date);let list=purData.filter(p=>p.name.toLowerCase()===fullName.toLowerCase()&&p.date===date);if(!list.length){cont.innerHTML='Intha Date La '+fullName+' Oda Purchase Illa';return}let html='<table class="partTable"><tr><th>No</th><th>Particulars</th><th>Rate</th><th>Wt</th><th>Bags</th><th>Amt</th></tr>';let tot=0;list.forEach(p=>{p.items.forEach(it=>{html+=`<tr><td>${p.no}</td><td>${it.part}</td><td>${it.rate}</td><td>${it.wt}</td><td>${it.bags}</td><td>${it.amt}</td></tr>`;tot+=parseFloat(it.amt)||0})});html+=`<tr style="background:#ffffcc;font-weight:bold"><td colspan="5">TOTAL</td><td>${tot.toFixed(2)}</td></tr></table>`;cont.innerHTML=html}
function getItems(){
let items=[];
document.querySelectorAll('#pitems tr').forEach(r=>{
let rate=r.cells[0].firstChild.value;
let part=r.cells[1].firstChild.value;
let wt=r.cells[2].firstChild.value;
let bags=r.cells[3].firstChild.value;
let tw=r.cells[4].innerText;
let amt=r.cells[5].innerText;
if(part||rate||wt) items.push({rate,part,wt,bags,tw,amt});
});
return items;
}
function savePur(){let name=document.getElementById('pname').value.trim();if(!name){alert('Party Name Type Pannu');return}let fullName=currentDistrict?name+' - '+currentDistrict:name;let obj={id:currentId||Date.now(),no:document.getElementById('pbno').value,name:fullName,party:name,district:currentDistrict,date:document.getElementById('pdate').value,items:getItems(),footBags:document.getElementById('footBags').innerText,footWeight:document.getElementById('footWeight').innerText,footAmt:document.getElementById('footAmt').innerText,comOpt:document.getElementById('comOption').value,comAmt:document.getElementById('comAmt').innerText,billAmt:document.getElementById('billAmt').innerText,prevBal:document.getElementById('prevBal').value,netBal:document.getElementById('netBal').innerText,receivedAmt:document.getElementById('receivedAmt').value,payDate:document.getElementById('payDate').value,payType:document.getElementById('payType').value,remainingBal:((parseFloat(document.getElementById('netBal').innerText)||0)-(parseFloat(document.getElementById('receivedAmt').value)||0)).toFixed(2)};if(currentId){let idx=purData.findIndex(p=>p.id===currentId);if(idx>-1)purData[idx]=obj}else{purData.push(obj)}saveLS();renderHistory();alert('Saved! Bill No: '+obj.no+' - '+fullName+' - Remaining: '+obj.remainingBal)}
function cleanEmptyRows(){
document.querySelectorAll('#pitems tr').forEach(r=>{
let part=r.cells[1].firstChild.value.trim();
let rate=r.cells[0].firstChild.value.trim();
let wt=r.cells[2].firstChild.value.trim();
if(!part && !rate && !wt){ r.remove(); }
});
}
function preparePrint(){
cleanEmptyRows();
document.querySelectorAll('#pitems tr').forEach(r=>{
let xCell = r.cells[6];
if(xCell) xCell.style.display='none';
});
let th = document.querySelector('.billTable th:last-child');
if(th) th.style.display='none';
document.querySelectorAll('.billTable tfoot td:last-child').forEach(td=>{td.style.display='none'});
let pname=document.getElementById('pname');
let psel=document.getElementById('partySelect');
let dist=document.getElementById('districtInput');
if(pname) pname.style.display='none';
if(psel) psel.style.display='none';
if(dist) dist.style.display='none';
let pdateVal=document.getElementById('pdate').value;
let pbnoVal=document.getElementById('pbno').value;
let printDate=document.getElementById('printDate');
let pbnoText=document.getElementById('pbnoText');
if(printDate){printDate.innerText=fmtDate(pdateVal);printDate.style.display='inline';}
if(pbnoText){pbnoText.innerText=pbnoVal;pbnoText.style.display='inline';}
let pdate=document.getElementById('pdate');
let pbno=document.getElementById('pbno');
if(pdate) pdate.style.display='none';
if(pbno) pbno.style.display='none';
let metaRight=document.querySelector('.metaRight');
if(metaRight) metaRight.style.display='flex';
updatePaymentInfo();
}
function printPur(){
preparePrint();
window.print();
setTimeout(()=>{ location.reload(); },1000);
}
function downloadPDF(){
preparePrint();
let name=document.getElementById('pname').value||'Bill';
let no=document.getElementById('pbno').value||'0';
let el=document.getElementById('printArea');
let win=window.open('','_blank');
win.document.write('<html><head><title>Bill '+no+'</title><link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Playfair+Display:wght@700&display=swap" rel="stylesheet"><style>@page{size:A4 portrait;margin:0}body{font-family:Tahoma,Arial;padding:0;margin:0}.billBox,.billBox *{font-weight:bold!important}table{width:100%;border-collapse:collapse;table-layout:fixed;flex:none}th,td{border:1px solid #1a7a3a;padding:6px 8px;font-size:15px;font-weight:bold;color:#000;text-align:center!important;line-height:1.3!important;white-space:normal!important;word-break:break-word!important;overflow-wrap:break-word!important}th:nth-child(1){width:12%}th:nth-child(2),td:nth-child(2){width:28%}th:nth-child(3){width:18%}th:nth-child(4){width:10%}th:nth-child(5){width:14%}th:nth-child(6){width:18%}td:nth-child(5),td:nth-child(6){white-space:nowrap!important}td:nth-child(1),td:nth-child(2),td:nth-child(3),td:nth-child(4),td:nth-child(5),td:nth-child(6){background:#fff2cc!important}tr{height:auto!important}h1{background:none!important;-webkit-text-fill-color:#E65100!important;color:#E65100!important;font-weight:bold!important;font-size:20px!important;text-align:center;font-family:"Playfair Display",serif;margin:2px 0;text-shadow:none!important;letter-spacing:3px;text-transform:uppercase}.billHead2{text-align:center;border:4px double #1a7a3a;padding:12px 10px;background:#e8f5e9!important;-webkit-print-color-adjust:exact;print-color-adjust:exact}.sub{font-family:"Playfair Display",serif;font-size:12px}.addr{font-size:11px}.cell{color:#c62828;font-weight:bold}.cash{font-family:"Playfair Display",serif;font-size:10px;letter-spacing:4px;color:#1a7a3a}.advance{font-family:"Playfair Display",serif;font-size:14px;letter-spacing:2px;color:#1a7a3a;font-weight:bold}.fresh{font-family:"Playfair Display",serif;font-size:16px;letter-spacing:3px;color:#1a7a3a;font-weight:bold}.billBox{width:210mm;min-height:297mm;margin:0 auto;border:3px solid #1a7a3a;padding:10mm 8mm;display:block;box-sizing:border-box}.billTable{flex:none;height:auto}input{border:none;background:transparent;font-size:15px;font-weight:bold;color:#000}th{background:#1a237e;color:#fff;font-weight:bold}.noPrint,th:last-child,td:last-child,.varavuBox{display:none!important}#pname,#partySelect,#districtInput,#pdate,#pbno{display:none!important}#partyTamilDisplay{display:block!important;font-size:15px!important;font-weight:bold!important;text-align:left!important}#paymentInfo{display:block!important;background:#e8f5e9!important}#printDate,#pbnoText{display:inline!important;font-weight:bold!important}.metaRight{display:flex!important}.billMeta{display:flex!important;justify-content:space-between!important;align-items:flex-start!important;width:100%}.metaLeft{text-align:left!important;flex:1}</style></head><body><div class="billBox">'+el.innerHTML+'</div></body></html>');
win.document.close();
setTimeout(()=>{win.print();},500);
}
function newCash(){currentId=null;currentDistrict='';document.getElementById('pbno').value=(purData.length+1);document.getElementById('pname').value='';document.getElementById('partySelect').value='';document.getElementById('districtInput').value='';document.getElementById('masterBox').style.display='none';document.getElementById('partyTamilDisplay').innerText='';document.getElementById('printDate').innerText='';document.getElementById('printDate').style.display='none';document.getElementById('pbnoText').innerText='';document.getElementById('pbnoText').style.display='none';document.getElementById('pdate').value=todayStr();document.getElementById('pdate').style.display='inline-block';document.getElementById('pdate').type='date';document.querySelector('.metaRight').style.display='flex';document.getElementById('receivedAmt').value=0;document.getElementById('payDate').value=todayStr();document.getElementById('payType').value='Cash';document.getElementById('varavuInfo').innerText='';document.getElementById('varavuRemaining').innerText='';document.getElementById('pitems').innerHTML='';document.getElementById('prevBal').value=0;document.getElementById('comOption').value='yes';addRow();addRow();addRow();calcPur();document.getElementById('prevBox').innerHTML='Party Name Type Panna - Previous Amount Manual Type Pannunga';document.getElementById('prevInfo').innerText='';renderParticulars();renderHistory()}
function findPur(){let no=prompt('Bill No Type Pannu:');if(!no)return;let p=purData.find(x=>x.no==no);if(!p){alert('Bill Illa');return}loadPur(p)}
function loadPur(p){currentId=p.id;document.getElementById('pbno').value=p.no;let n=p.name||'';if(p.district){document.getElementById('pname').value=p.party||n.split(' - ')[0];currentDistrict=p.district;document.getElementById('districtInput').value=p.district}else if(n.includes(' - ')){let parts=n.split(' - ');document.getElementById('pname').value=parts[0];currentDistrict=parts[1];document.getElementById('districtInput').value=parts[1]}else{document.getElementById('pname').value=n;currentDistrict='';document.getElementById('districtInput').value=''}document.getElementById('pdate').value=p.date;document.getElementById('pdate').type='date';document.getElementById('pdate').style.display='inline-block';document.querySelector('.metaRight').style.display='flex';document.getElementById('printDate').style.display='none';document.getElementById('pbnoText').style.display='none';document.getElementById('receivedAmt').value=p.receivedAmt||0;document.getElementById('payDate').value=p.payDate||todayStr();document.getElementById('payType').value=p.payType||'Cash';document.getElementById('pitems').innerHTML='';(p.items||[]).forEach(it=>addRow(it.rate,it.part,it.wt,it.bags));document.getElementById('comOption').value=p.comOpt||'yes';document.getElementById('prevBal').value=p.prevBal||0;calcPur();autoPrevBal();renderHistory()}
function loadPurById(id){
let p=purData.find(x=>x.id==id);
if(!p){alert('Bill Illa');return}
loadPur(p);
window.scrollTo({top:0,behavior:'smooth'});
}
function cancelPur(){if(confirm('Delete Pannava?')){purData=purData.filter(p=>p.id!==currentId);saveLS();renderHistory();newCash()}}
function exitPur(){alert('Exit - Browser Close Pannu')}
function renderHistory(){
let list=document.getElementById('histList');
let selDate=document.getElementById('pdate').value;
let cust=document.getElementById('filterCust').value.trim().toLowerCase();
let filtered=purData;
if(selDate) filtered=filtered.filter(p=>p.date===selDate);
if(cust)filtered=filtered.filter(p=>p.name.toLowerCase().includes(cust));
filtered.sort((a,b)=>new Date(b.date)-new Date(a.date));
document.getElementById('dateInfo').innerText=selDate?fmtDate(selDate)+' - '+filtered.length+' Bills':'All Bills';
document.getElementById('custInfo').innerText=cust?filtered.length+' Bills for '+cust.toUpperCase():'';
list.innerHTML=filtered.map(p=>`
<div class="histItem" data-id="${p.id}">
<div onclick="loadPurById(${p.id})" style="flex:1">
<b>#${p.no} ${p.name}</b> - ${fmtDate(p.date)} - Rs.${p.netBal}<br>
<small>${(p.items||[]).length} items | ${p.footBags||0} Bags | Rec: Rs.${p.receivedAmt||0} ${p.payType||''} ${p.payDate?fmtDate(p.payDate):''} | Rem: Rs.${p.remainingBal||p.netBal}</small>
</div>
<button class="editBtn" onclick="loadPurById(${p.id})">Edit</button>
</div>`).join('')||'Intha Date La No Bills';
}
function showToday(){viewMode='today';renderHistory()}
function showYesterday(){viewMode='yesterday';renderHistory()}
function showAll(){viewMode='all';document.getElementById('viewDate').value='';renderHistory()}
function clearCustFilter(){document.getElementById('filterCust').value='';renderHistory()}
function exportData(){let blob=new Blob([JSON.stringify(purData)],{type:'application/json'});let a=document.createElement('a');a.href=URL.createObjectURL(blob);a.download='ct_vegetables_backup_'+todayStr()+'.json';a.click()}
function importData(){let inp=document.createElement('input');inp.type='file';inp.accept='.json';inp.onchange=e=>{let f=e.target.files[0];let r=new FileReader();r.onload=()=>{purData=JSON.parse(r.result);saveLS();renderHistory();alert('Restore Aayiduchu')};r.readAsText(f)};inp.click()}
function autoBackup(){localStorage.setItem('autoBackup_'+todayStr(),JSON.stringify(purData));document.getElementById('backupInfo').innerText='Auto Backup Done: '+new Date().toLocaleTimeString()}
document.getElementById('viewDate').addEventListener('change',()=>{viewMode='date';renderHistory()});
document.getElementById('pdate').addEventListener('change',function(){autoPrevBal();renderParticulars();renderHistory();});
document.getElementById('pdate').addEventListener('input',function(){autoPrevBal();renderParticulars();renderHistory();});
newCash();renderHistory();
</script></body></html>
