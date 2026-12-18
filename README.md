mkdir -p /home/user/pv && cat > /home/user/pv/widget.html <<'EOF'
<style>
.pv{width:100%;max-width:758px;color:var(--color-text-primary);font-size:13px}
.pv-head{display:flex;justify-content:space-between;align-items:flex-start;gap:12px;flex-wrap:wrap}
.pv-title{font-size:20px;font-weight:600;letter-spacing:-.01em}
.pv-sub{font-size:12px;color:var(--color-text-secondary);margin-top:5px;display:flex;align-items:center}
.livedot{width:7px;height:7px;border-radius:50%;background:var(--color-success);display:inline-block;margin-right:7px;animation:pulse 1.8s ease-in-out infinite}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.3}}
.simwrap{display:flex;gap:8px;flex-wrap:wrap}
.simsel{min-height:44px;padding:0 10px;border-radius:var(--radius-8);border:1px solid var(--color-border-default);background:var(--color-bg-surface);color:var(--color-text-primary);font-size:13px}
.pv-btn{min-height:44px;padding:0 15px;border:none;border-radius:var(--radius-8);background:var(--color-brand-primary);color:var(--color-text-on-brand);font-size:13px;font-weight:600;cursor:pointer}
.pv-btn:hover{opacity:.9}
.kpis{display:grid;grid-template-columns:repeat(4,minmax(0,1fr));gap:10px;margin-top:16px}
@media(max-width:600px){.kpis{grid-template-columns:repeat(2,minmax(0,1fr))}}
.kpi{background:var(--color-bg-surface);border:1px solid var(--color-border-default);border-radius:var(--radius-12);padding:10px 12px}
.kpi-lab{font-size:11px;text-transform:uppercase;letter-spacing:.05em;color:var(--color-text-secondary)}
.kpi-val{font-size:18px;font-weight:600;margin-top:5px;font-variant-numeric:tabular-nums}
.chips{display:flex;gap:8px;flex-wrap:wrap;margin-top:16px}
.chip{min-height:38px;padding:0 14px;border-radius:999px;border:1px solid var(--color-border-default);background:var(--color-bg-surface);color:var(--color-text-secondary);font-size:12px;cursor:pointer}
.chip.on{border-color:var(--color-brand-primary);color:var(--color-brand-primary)}
.tablecard{margin-top:12px;background:var(--color-bg-surface);border:1px solid var(--color-border-default);border-radius:var(--radius-12);overflow:hidden}
.scroll{overflow-x:auto}
.tbl{width:100%;min-width:640px;border-collapse:collapse}
.tbl th{text-align:left;font-size:11px;font-weight:600;text-transform:uppercase;letter-spacing:.05em;color:var(--color-text-secondary);padding:10px 12px;border-bottom:1px solid var(--color-border-default);white-space:nowrap}
.tbl th.r{text-align:right}
.tbl td{padding:11px 12px;border-bottom:1px solid var(--color-border-subtle);vertical-align:middle}
.tbl tr.main{cursor:pointer}
.tbl tr.main:hover td{background:var(--color-bg-subtle)}
.tbl tr.fresh td{animation:flash 2s ease-out}
@keyframes flash{from{background:var(--color-bg-subtle)}to{background:transparent}}
td.t{font-size:12px;color:var(--color-text-secondary);white-space:nowrap;font-variant-numeric:tabular-nums}
td.payer{font-weight:500;white-space:nowrap}
td.muted{color:var(--color-text-tertiary);font-weight:400}
td.code{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:12px;letter-spacing:.03em;white-space:nowrap}
td.amt{text-align:right;font-variant-numeric:tabular-nums;font-weight:600;white-space:nowrap}
.chb{display:inline-block;font-family:ui-monospace,monospace;font-size:10px;letter-spacing:.06em;padding:3px 7px;border-radius:var(--radius-4);background:var(--color-bg-subtle);border:1px solid var(--color-border-subtle);color:var(--color-text-secondary);white-space:nowrap}
.pill{display:inline-block;font-size:11px;font-weight:600;padding:3px 9px;border-radius:999px;white-space:nowrap;border:none}
tr.detail td{background:var(--color-bg-subtle);padding:12px 14px;border-bottom:1px solid var(--color-border-default)}
.dgrid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px 18px}
.dcell{font-size:12px;line-height:1.45}
.dcell span{display:block;font-size:10px;text-transform:uppercase;letter-spacing:.05em;color:var(--color-text-tertiary);margin-bottom:2px}
pre.raw{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:11px;line-height:1.55;background:var(--color-bg-surface);border:1px solid var(--color-border-subtle);border-radius:var(--radius-8);padding:10px 12px;margin:10px 0 0;overflow-x:auto;white-space:pre;color:var(--color-text-secondary)}
.vbox{margin-top:12px;background:var(--color-bg-surface);border:1px solid var(--color-border-default);border-radius:var(--radius-12);padding:14px}
.vlab{font-size:13px;font-weight:600}
.vhint{font-size:11px;color:var(--color-text-secondary);margin-top:3px;line-height:1.5}
.vrow{display:flex;gap:8px;margin-top:10px;flex-wrap:wrap}
.vinput{flex:1;min-width:190px;min-height:44px;padding:0 12px;border-radius:var(--radius-8);border:1px solid var(--color-border-input);background:var(--color-bg-page);color:var(--color-text-primary);font-family:ui-monospace,monospace;font-size:14px;letter-spacing:.05em;text-transform:uppercase}
.vinput:focus{outline:none;border-color:var(--color-border-focus)}
.vcard{margin-top:12px;border-radius:var(--radius-8);padding:10px 12px}
.vch{font-size:13px;font-weight:600}
.vcb{font-size:12px;margin-top:4px;line-height:1.55}
.vcn{font-size:11px;margin-top:6px;line-height:1.5;opacity:.88}
</style>
<div class="pv">
  <div class="pv-head">
    <div>
      <div class="pv-title">Payment verification ledger</div>
      <div class="pv-sub"><span class="livedot"></span>Live feed &mdash; one row per payment received</div>
    </div>
    <div class="simwrap">
      <select id="simCh" class="simsel" aria-label="Channel to simulate">
        <option value="random">Random channel</option>
        <option value="paybill">Paybill</option>
        <option value="till">Buy goods (till)</option>
        <option value="pochi">Pochi la Biashara</option>
        <option value="send">Send money</option>
        <option value="bank">Bank transfer</option>
      </select>
      <button id="simBtn" class="pv-btn" type="button">Simulate payment</button>
    </div>
  </div>
  <div class="kpis">
    <div class="kpi"><div class="kpi-lab">Received today</div><div class="kpi-val" id="kRec">&ndash;</div></div>
    <div class="kpi"><div class="kpi-lab">Payments</div><div class="kpi-val" id="kCnt">&ndash;</div></div>
    <div class="kpi"><div class="kpi-lab">Matched</div><div class="kpi-val" id="kMat">&ndash;</div></div>
    <div class="kpi"><div class="kpi-lab">Needs review</div><div class="kpi-val" id="kFlg">&ndash;</div></div>
  </div>
  <div class="chips" id="chips"></div>
  <div class="tablecard">
    <div class="scroll">
      <table class="tbl">
        <thead>
          <tr><th>Time</th><th>Paid by</th><th>Channel</th><th>Unique code</th><th class="r">Amount (KES)</th><th>Status</th></tr>
        </thead>
        <tbody id="tb"></tbody>
      </table>
    </div>
  </div>
  <div class="vbox">
    <div class="vlab">Check a code a customer sent you</div>
    <div class="vhint">Matched against payments your business actually received &mdash; not against a forwarded screenshot</div>
    <div class="vrow">
      <input id="vIn" class="vinput" placeholder="e.g. UCB0CD6E8H" autocomplete="off">
      <button id="vBtn" class="pv-btn" type="button">Verify</button>
    </div>
    <div id="vOut"></div>
  </div>
</div>
<script>
(function(){
  var CH={paybill:{lab:'PAYBILL',name:'Paybill'},till:{lab:'TILL',name:'Buy goods'},pochi:{lab:'POCHI',name:'Pochi la Biashara'},send:{lab:'SEND',name:'Send money'},bank:{lab:'BANK',name:'Bank transfer'}};
  var ST={matched:{lab:'Matched',cls:'c-green'},unallocated:{lab:'Unallocated',cls:'c-amber'},duplicate:{lab:'Duplicate',cls:'c-red'}};
  var nf=new Intl.NumberFormat('en-KE');
  var uidc=0;
  function esc(s){return String(s==null?'':s).replace(/[&<>"]/g,function(c){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c];});}
  function pad(n){return n<10?'0'+n:''+n;}
  function pb(code,time,amt,ref,msisdn,f,m,l){
    return {TransactionType:'Pay Bill',TransID:code,TransTime:time,TransAmount:amt,BusinessShortCode:'4123456',BillRefNumber:ref,InvoiceNumber:'',OrgAccountBalance:'842300.00',ThirdPartyTransID:'',MSISDN:msisdn,FirstName:f,MiddleName:m,LastName:l};
  }
  function bg(code,time,amt,msisdn){
    return {TransactionType:'Buy Goods and Services',TransID:code,TransTime:time,TransAmount:amt,BusinessShortCode:'5312001',BillRefNumber:'',InvoiceNumber:'',OrgAccountBalance:'156400.00',ThirdPartyTransID:'',MSISDN:msisdn,FirstName:'',MiddleName:'',LastName:''};
  }
  var SRC_C2B='Daraja C2B confirmation webhook';
  var ledger=[
    {t:'11:42',payer:'Njeri Traders Ltd',ch:'bank',code:'EQX26121800192',amount:148000,ref:'INV-2051',status:'matched',msisdn:'n/a',source:'Bank transaction webhook',
     raw:{event:'transaction.posted',bank:'Equity',reference:'EQX26121800192',value_date:'2026-12-18',credit:148000,currency:'KES',narration:'RTGS INWARD - NJERI TRADERS LTD',remitter:'Njeri Traders Ltd'}},
    {t:'10:31',payer:'Grace Achieng Odhiambo',ch:'till',code:'SJN1A2B3C4',amount:2300,ref:'',status:'matched',msisdn:'254733111222',source:SRC_C2B,note:'Matched by the code the customer showed at the counter',
     raw:bg('SJN1A2B3C4','20261218103105','2300.00','254733111222')},
    {t:'10:03',payer:'Peter Kamau Njoroge',ch:'pochi',code:'TCD8XYZ21K',amount:950,ref:'',status:'unallocated',msisdn:'254701998877',source:'M-Pesa Business Hub statement sync',note:'No order attached to this wallet payment yet',
     raw:{source:'business_statement',wallet:'Pochi la Biashara',TransID:'TCD8XYZ21K',TransTime:'20261218100305',paid_by:'PETER KAMAU NJOROGE',MSISDN:'254701998877',TransAmount:'950.00'}},
    {t:'09:58',payer:'John Mwangi Karanja',ch:'paybill',code:'UCB0CD6E8H',amount:12500,ref:'INV-2043',status:'matched',msisdn:'254712345678',source:SRC_C2B,
     raw:pb('UCB0CD6E8H','20261218095822','12500.00','INV-2043','254712345678','John','Mwangi','Karanja')},
    {t:'09:58',payer:'John Mwangi Karanja',ch:'paybill',code:'UCB0CD6E8H',amount:12500,ref:'INV-2043',status:'duplicate',msisdn:'254712345678',source:SRC_C2B,note:'Second callback for the same code - dropped by the idempotency check',
     raw:pb('UCB0CD6E8H','20261218095822','12500.00','INV-2043','254712345678','John','Mwangi','Karanja')},
    {t:'09:14',payer:'Mary Wanjiku Njeri',ch:'send',code:'TCD4QT9L7M',amount:1500,ref:'',status:'unallocated',msisdn:'254720556677',source:'M-Pesa statement / SMS parse',note:'Person-to-person transfers send no callback - read from your own statement',
     raw:{source:'statement_sync',type:'Send Money',TransID:'TCD4QT9L7M',TransTime:'20261218091440',from:'MARY WANJIKU NJERI',MSISDN:'254720556677',TransAmount:'1500.00'}},
    {t:'08:47',payer:'Samuel Ochieng Otieno',ch:'paybill',code:'UCB0CC92K1',amount:6400,ref:'INV-2042',status:'matched',msisdn:'254711987654',source:SRC_C2B,
     raw:pb('UCB0CC92K1','20261218084711','6400.00','INV-2042','254711987654','Samuel','Ochieng','Otieno')},
    {t:'08:22',payer:'Faith Muthoni Wambui',ch:'paybill',code:'UCB0CC11A7',amount:32000,ref:'INV-2038',status:'matched',msisdn:'254799334411',source:SRC_C2B,
     raw:pb('UCB0CC11A7','20261218082203','32000.00','INV-2038','254799334411','Faith','Muthoni','Wambui')},
    {t:'07:55',payer:'',ch:'till',code:'SJN1A1B9D2',amount:1800,ref:'',status:'unallocated',msisdn:'254708112233',source:SRC_C2B,note:'Till callbacks often arrive without a name - match by amount and time, or by the code at the counter',
     raw:bg('SJN1A1B9D2','20261218075548','1800.00','254708112233')}
  ];
  ledger.forEach(function(r){r.u=++uidc;});
  var activeFilter='all';
  var openSet=new Set();
  var tb=document.getElementById('tb'),chipsEl=document.getElementById('chips'),vIn=document.getElementById('vIn'),vOut=document.getElementById('vOut'),sel=document.getElementById('simCh');
  function drawChips(){
    var items=[['all','All'],['paybill','Paybill'],['till','Buy goods'],['pochi','Pochi'],['send','Send money'],['bank','Bank']];
    chipsEl.innerHTML=items.map(function(c){
      var n=c[0]==='all'?ledger.length:ledger.filter(function(r){return r.ch===c[0];}).length;
      return '<button type="button" class="chip '+(activeFilter===c[0]?'on':'')+'" data-k="'+c[0]+'">'+c[1]+' <span style="opacity:.6">'+n+'</span></button>';
    }).join('');
  }
  function rowHtml(r){
    var st=ST[r.status];
    var payer=r.payer?'<td class="payer">'+esc(r.payer)+'</td>':'<td class="payer muted">Not provided</td>';
    var main='<tr class="main '+(r.fresh?'fresh':'')+'" data-u="'+r.u+'"><td class="t">'+r.t+'</td>'+payer+
      '<td><span class="chb">'+CH[r.ch].lab+'</span></td><td class="code">'+esc(r.code)+'</td>'+
      '<td class="amt">'+nf.format(r.amount)+'</td><td><span class="pill '+st.cls+'">'+st.lab+'</span></td></tr>';
    if(!openSet.has(r.u))return main;
    var det='<tr class="detail"><td colspan="6"><div class="dgrid">'+
      '<div class="dcell"><span>Source</span>'+esc(r.source)+'</div>'+
      '<div class="dcell"><span>Reference</span>'+(r.ref?esc(r.ref):'none supplied')+'</div>'+
      '<div class="dcell"><span>MSISDN</span>'+esc(r.msisdn||'n/a')+'</div>'+
      '<div class="dcell"><span>Note</span>'+esc(r.note||'-')+'</div>'+
      '</div><pre class="raw">'+esc(JSON.stringify(r.raw,null,2))+'</pre></td></tr>';
    return main+det;
  }
  function render(){
    var rows=ledger.filter(function(r){return activeFilter==='all'||r.ch===activeFilter;});
    if(!rows.length){tb.innerHTML='<tr><td colspan="6" style="padding:22px;text-align:center;color:var(--color-text-tertiary)">No payments on this channel yet</td></tr>';}
    else{tb.innerHTML=rows.map(rowHtml).join('');}
    var uniq=ledger.filter(function(r){return r.status!=='duplicate';});
    var total=uniq.reduce(function(s,r){return s+r.amount;},0);
    document.getElementById('kRec').textContent=nf.format(total);
    document.getElementById('kCnt').textContent=uniq.length;
    document.getElementById('kMat').textContent=ledger.filter(function(r){return r.status==='matched';}).length;
    document.getElementById('kFlg').textContent=ledger.filter(function(r){return r.status!=='matched';}).length;
    drawChips();
    ledger.forEach(function(r){r.fresh=false;});
    if(typeof _reportHeight==='function')_reportHeight();
  }
  chipsEl.addEventListener('click',function(e){
    var b=e.target.closest?e.target.closest('.chip'):null; if(!b)return;
    activeFilter=b.getAttribute('data-k'); render();
  });
  tb.addEventListener('click',function(e){
    var tr=e.target.closest?e.target.closest('tr.main'):null; if(!tr)return;
    var u=+tr.getAttribute('data-u');
    if(openSet.has(u)){openSet.delete(u);}else{openSet.add(u);}
    render();
  });
  var NAMES=['Alice Nyambura Githinji','Dennis Mutua Kilonzo','Eunice Adhiambo Owino','Victor Njuguna Kariuki','Winnie Chebet Rotich','Hassan Abdi Mohamed','Lucy Wairimu Kariuki','Brian Otieno Ouma','Caroline Mueni Musyoka'];
  var AMTS=[250,500,750,1200,1850,2500,3900,5200,7800,15400];
  var AL='ABCDEFGHJKLMNPQRSTUVWXYZ123456789';
  function rnd(n){var s='';for(var i=0;i<n;i++){s+=AL[Math.floor(Math.random()*AL.length)];}return s;}
  function genCode(ch){
    if(ch==='paybill')return 'UCB0C'+rnd(5);
    if(ch==='till')return 'SJN1A'+rnd(5);
    if(ch==='pochi'||ch==='send')return 'TCD'+rnd(7);
    return 'EQX2612'+Math.floor(10000+Math.random()*89999);
  }
  function tsNow(){var d=new Date();return ''+d.getFullYear()+pad(d.getMonth()+1)+pad(d.getDate())+pad(d.getHours())+pad(d.getMinutes())+pad(d.getSeconds());}
  function simulate(){
    var opts=['paybill','paybill','till','pochi','send','bank'];
    var ch=sel.value==='random'?opts[Math.floor(Math.random()*opts.length)]:sel.value;
    var nm=NAMES[Math.floor(Math.random()*NAMES.length)];
    var parts=nm.split(' ');
    var amt=AMTS[Math.floor(Math.random()*AMTS.length)];
    var now=new Date(),T=tsNow(),t=pad(now.getHours())+':'+pad(now.getMinutes());
    var ms='2547'+Math.floor(10000000+Math.random()*89999999);
    var r={u:++uidc,t:t,payer:nm,ch:ch,amount:amt,ref:'',status:'unallocated',msisdn:ms,fresh:true,note:'',code:genCode(ch),source:SRC_C2B,raw:{}};
    if(ch==='paybill'){
      r.ref='INV-'+Math.floor(2050+Math.random()*400); r.status='matched';
      r.raw=pb(r.code,T,amt.toFixed(2),r.ref,ms,parts[0],parts[1]||'',parts.slice(2).join(' '));
    }else if(ch==='till'){
      r.raw=bg(r.code,T,amt.toFixed(2),ms);
      r.note='Till has no account reference - payer name is not sent by M-Pesa';
    }else if(ch==='pochi'){
      r.source='M-Pesa Business Hub statement sync';
      r.raw={source:'business_statement',wallet:'Pochi la Biashara',TransID:r.code,TransTime:T,paid_by:nm.toUpperCase(),MSISDN:ms,TransAmount:amt.toFixed(2)};
    }else if(ch==='send'){
      r.source='M-Pesa statement / SMS parse';
      r.raw={source:'statement_sync',type:'Send Money',TransID:r.code,TransTime:T,from:nm.toUpperCase(),MSISDN:ms,TransAmount:amt.toFixed(2)};
    }else{
      r.source='Bank transaction webhook'; r.ref='INV-'+Math.floor(2050+Math.random()*400); r.status='matched';
      r.raw={event:'transaction.posted',bank:'Equity',reference:r.code,value_date:'2026-12-18',credit:amt,currency:'KES',narration:'RTGS INWARD - '+nm.toUpperCase(),remitter:nm};
    }
    if(Math.random()<0.12){
      var cand=ledger.filter(function(x){return x.status!=='duplicate';});
      if(cand.length){
        var c=cand[Math.floor(Math.random()*cand.length)];
        r.code=c.code; r.amount=c.amount; r.payer=c.payer; r.ch=c.ch; r.status='duplicate'; r.raw=c.raw;
        r.note='Replayed callback for '+c.code+' - already recorded, ignored';
      }
    }
    ledger.unshift(r);
    activeFilter='all';
    render();
  }
  document.getElementById('simBtn').addEventListener('click',simulate);
  function verify(){
    var q=vIn.value.trim().toUpperCase().replace(/\s+/g,'');
    if(!q){vOut.innerHTML='';return;}
    var hits=ledger.filter(function(r){return r.code.toUpperCase()===q;});
    var main=hits.filter(function(r){return r.status!=='duplicate';})[0]||hits[0];
    if(!main){
      vOut.innerHTML='<div class="vcard c-red"><div class="vch">No record in your ledger</div><div class="vcb">Nothing has arrived with code <b>'+esc(q)+'</b> on your Paybill, till, Pochi, send-money or bank feeds.</div><div class="vcn">Do not release goods on this code. It may be mistyped, belong to another merchant\'s statement, or come from a forged SMS screenshot. Check M-Pesa Business Hub or the bank statement directly.</div></div>';
    }else{
      var dup=hits.length>1;
      vOut.innerHTML='<div class="vcard c-green"><div class="vch">In your ledger &mdash; '+ST[main.status].lab+'</div><div class="vcb"><b>'+esc(main.payer||'Name not provided')+'</b> &middot; '+CH[main.ch].name+' &middot; KES '+nf.format(main.amount)+' &middot; '+main.t+' &middot; '+(main.ref?esc(main.ref):'no reference')+'</div><div class="vcn">Source: '+esc(main.source)+(dup?' &middot; duplicate callbacks for this code were ignored.':'.')+'</div></div>';
    }
    if(typeof _reportHeight==='function')_reportHeight();
  }
  document.getElementById('vBtn').addEventListener('click',verify);
  vIn.addEventListener('keydown',function(e){if(e.key==='Enter'){verify();}});
  render();
})();
</script>
EOF
python3 - <<'PY'
import re
s=open('/home/user/pv/widget.html').read()
m=re.findall(r'<script>(.*?)</script>', s, re.S)
open('/home/user/pv/w.js','w').write('\n'.join(m))
  cat > /home/user/pv/widget2.html <<'EOF'
<style>
.pv{width:100%;max-width:758px;color:var(--color-text-primary);font-size:13px}
.pv-head{display:flex;justify-content:space-between;align-items:flex-start;gap:12px;flex-wrap:wrap}
.pv-title{font-size:20px;font-weight:600;letter-spacing:-.01em}
.pv-sub{font-size:12px;color:var(--color-text-secondary);margin-top:5px;display:flex;align-items:center}
.livedot{width:7px;height:7px;border-radius:50%;background:var(--color-success);display:inline-block;margin-right:7px;animation:pulse 1.8s ease-in-out infinite}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.3}}
.simwrap{display:flex;gap:8px;flex-wrap:wrap}
.simsel{min-height:44px;padding:0 10px;border-radius:var(--radius-8);border:1px solid var(--color-border-default);background:var(--color-bg-surface);color:var(--color-text-primary);font-size:13px}
.pv-btn{min-height:44px;padding:0 15px;border:none;border-radius:var(--radius-8);background:var(--color-brand-primary);color:var(--color-text-on-brand);font-size:13px;font-weight:600;cursor:pointer}
.pv-btn:hover{opacity:.9}
.tallies{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px;margin-top:16px}
@media(max-width:560px){.tallies{grid-template-columns:1fr}}
.tally{background:var(--color-bg-surface);border:1px solid var(--color-border-default);border-radius:var(--radius-12);padding:12px 14px}
.tlab{font-size:11px;text-transform:uppercase;letter-spacing:.05em;color:var(--color-text-secondary)}
.tval{font-size:24px;font-weight:600;margin-top:6px;font-variant-numeric:tabular-nums;letter-spacing:-.02em}
.tsub{font-size:11px;color:var(--color-text-tertiary);margin-top:4px}
.panel{margin-top:12px;background:var(--color-bg-surface);border:1px solid var(--color-border-default);border-radius:var(--radius-12);padding:14px}
.prow{display:flex;justify-content:space-between;align-items:baseline;gap:10px;flex-wrap:wrap}
.ptitle{font-size:13px;font-weight:600}
.preadout{font-size:12px;color:var(--color-text-secondary);font-variant-numeric:tabular-nums}
.chart{position:relative;height:150px;margin-top:12px}
.grid{position:absolute;inset:0;display:flex;flex-direction:column;justify-content:space-between;pointer-events:none}
.grid span{display:block;border-top:1px dashed var(--color-border-subtle)}
.bars{position:absolute;inset:0;display:flex;align-items:flex-end;gap:5px}
.barcol{flex:1;height:100%;display:flex;align-items:flex-end;justify-content:center;cursor:pointer}
.bar{width:100%;max-width:32px;border-radius:4px 4px 0 0;background:var(--color-brand-secondary);opacity:.5;transition:height .4s ease,opacity .18s}
.barcur{background:var(--color-brand-primary);opacity:1}
.barcol:hover .bar{opacity:.85}
.xax{display:flex;gap:5px;margin-top:7px}
.xax div{flex:1;text-align:center;font-size:10px;color:var(--color-text-tertiary);letter-spacing:.02em}
.mix{margin-top:16px;border-top:1px solid var(--color-border-subtle);padding-top:12px}
.mixh{font-size:11px;text-transform:uppercase;letter-spacing:.05em;color:var(--color-text-secondary);margin-bottom:4px}
.mixrow{display:flex;align-items:center;gap:10px;margin-top:8px}
.mixlab{width:94px;font-size:12px;color:var(--color-text-secondary)}
.track{flex:1;height:8px;border-radius:999px;background:var(--color-bg-subtle);overflow:hidden}
.track i{display:block;height:100%;border-radius:999px;background:var(--color-brand-secondary)}
.mixval{width:92px;text-align:right;font-size:12px;font-variant-numeric:tabular-nums;font-weight:600}
.chips{display:flex;gap:8px;flex-wrap:wrap;margin-top:16px}
.chip{min-height:38px;padding:0 14px;border-radius:999px;border:1px solid var(--color-border-default);background:var(--color-bg-surface);color:var(--color-text-secondary);font-size:12px;cursor:pointer}
.chip.on{border-color:var(--color-brand-primary);color:var(--color-brand-primary)}
.note{margin-top:8px;font-size:12px;color:var(--color-text-secondary);min-height:17px}
.tablecard{margin-top:12px;background:var(--color-bg-surface);border:1px solid var(--color-border-default);border-radius:var(--radius-12);overflow:hidden}
.scroll{overflow-x:auto}
.tbl{width:100%;min-width:600px;border-collapse:collapse}
.tbl th{text-align:left;font-size:11px;font-weight:600;text-transform:uppercase;letter-spacing:.05em;color:var(--color-text-secondary);padding:10px 12px;border-bottom:1px solid var(--color-border-default);white-space:nowrap}
.tbl th.r{text-align:right}
.tbl td{padding:11px 12px;border-bottom:1px solid var(--color-border-subtle);vertical-align:middle}
.tbl tr.main{cursor:pointer}
.tbl tr.main:hover td{background:var(--color-bg-subtle)}
.tbl tr.fresh td{animation:flash 2s ease-out}
@keyframes flash{from{background:var(--color-bg-subtle)}to{background:transparent}}
td.t{font-size:12px;color:var(--color-text-secondary);white-space:nowrap;font-variant-numeric:tabular-nums}
td.payer{font-weight:500;white-space:nowrap}
td.muted{color:var(--color-text-tertiary);font-weight:400}
td.code{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:12px;letter-spacing:.03em;white-space:nowrap}
td.amt{text-align:right;font-variant-numeric:tabular-nums;font-weight:600;white-space:nowrap}
.chb{display:inline-block;font-family:ui-monospace,monospace;font-size:10px;letter-spacing:.06em;padding:3px 7px;border-radius:var(--radius-4);background:var(--color-bg-subtle);border:1px solid var(--color-border-subtle);color:var(--color-text-secondary);white-space:nowrap}
tr.detail td{background:var(--color-bg-subtle);padding:12px 14px;border-bottom:1px solid var(--color-border-default)}
.dgrid{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:10px 18px}
.dcell{font-size:12px;line-height:1.45}
.dcell span{display:block;font-size:10px;text-transform:uppercase;letter-spacing:.05em;color:var(--color-text-tertiary);margin-bottom:2px}
pre.raw{font-family:ui-monospace,SFMono-Regular,Menlo,monospace;font-size:11px;line-height:1.6;background:var(--color-bg-subtle);border:1px solid var(--color-border-subtle);border-radius:var(--radius-8);padding:10px 12px;margin:9px 0 0;overflow-x:auto;white-space:pre;color:var(--color-text-secondary)}
.msg{border:1px solid var(--color-border-subtle);border-radius:var(--radius-8);padding:11px 12px;margin-top:10px}
.msgh{display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap}
.msgtitle{font-size:12px;font-weight:600}
.vchip{font-size:10px;font-weight:700;text-transform:uppercase;letter-spacing:.05em;padding:2px 8px;border-radius:999px;border:1px solid;white-space:nowrap}
.vok{color:var(--color-success);border-color:var(--color-success)}
.vno{color:var(--color-warning);border-color:var(--color-warning)}
.msgfoot{font-size:11px;line-height:1.55;color:var(--color-text-secondary);margin-top:8px}
.vbox{margin-top:12px;background:var(--color-bg-surface);border:1px solid var(--color-border-default);border-radius:var(--radius-12);padding:14px}
.vlab{font-size:13px;font-weight:600}
.vhint{font-size:11px;color:var(--color-text-secondary);margin-top:3px;line-height:1.5}
.vrow{display:flex;gap:8px;margin-top:10px;flex-wrap:wrap}
.vinput{flex:1;min-width:190px;min-height:44px;padding:0 12px;border-radius:var(--radius-8);border:1px solid var(--color-border-input);background:var(--color-bg-page);color:var(--color-text-primary);font-family:ui-monospace,monospace;font-size:14px;letter-spacing:.05em;text-transform:uppercase}
.vinput:focus{outline:none;border-color:var(--color-border-focus)}
.vcard{margin-top:12px;border-radius:var(--radius-8);padding:10px 12px;border:1px solid}
.vch{font-size:13px;font-weight:600}
.vcb{font-size:12px;margin-top:4px;line-height:1.55}
.vcn{font-size:11px;margin-top:6px;line-height:1.5;color:var(--color-text-secondary)}
</style>
<div class="pv">
  <div class="pv-head">
    <div>
      <div class="pv-title">Payment verification ledger</div>
      <div class="pv-sub"><span class="livedot"></span>Live feed &mdash; one row per payment received</div>
    </div>
    <div class="simwrap">
      <select id="simCh" class="simsel" aria-label="Channel to simulate">
        <option value="random">Random channel</option>
        <option value="paybill">Paybill</option>
        <option value="till">Buy goods (till)</option>
        <option value="pochi">Pochi la Biashara</option>
        <option value="send">Send money</option>
        <option value="bank">Bank transfer</option>
      </select>
      <button id="simBtn" class="pv-btn" type="button">Simulate payment</button>
    </div>
  </div>

  <div class="tallies">
    <div class="tally"><div class="tlab">Today</div><div class="tval" id="tToday">&ndash;</div><div class="tsub" id="tTodaySub">&ndash;</div></div>
    <div class="tally"><div class="tlab">This month</div><div class="tval" id="tMonth">&ndash;</div><div class="tsub">December 2026</div></div>
    <div class="tally"><div class="tlab">This year</div><div class="tval" id="tYear">&ndash;</div><div class="tsub">January &ndash; December 2026</div></div>
  </div>

  <div class="panel">
    <div class="prow">
      <div class="ptitle">Money received through, 2026</div>
      <div class="preadout" id="readout"></div>
    </div>
    <div class="chart">
      <div class="grid"><span></span><span></span><span></span><span></span></div>
      <div class="bars" id="bars"></div>
    </div>
    <div class="xax" id="xax"></div>
    <div class="mix">
      <div class="mixh">Today, by channel</div>
      <div id="mix"></div>
    </div>
  </div>

  <div class="chips" id="chips"></div>
  <div class="note" id="note"></div>

  <div class="tablecard">
    <div class="scroll">
      <table class="tbl">
        <thead>
          <tr><th>Time</th><th>Paid by</th><th>Channel</th><th>Unique code</th><th class="r">Amount (KES)</th></tr>
        </thead>
        <tbody id="tb"></tbody>
      </table>
    </div>
  </div>

  <div class="panel">
    <div class="prow">
      <div class="ptitle">Where those numbers come from</div>
      <div class="preadout" id="ign">&ndash;</div>
    </div>
    <div class="msgfoot" style="margin-top:6px">Duplicates are matched on the transaction code. A message with no code falls back to amount + time + sender.</div>

    <div class="msg">
      <div class="msgh"><div class="msgtitle">M-Pesa C2B callback &middot; Paybill &middot; delivered twice</div><span class="vchip vno">same code &middot; counted once</span></div>
      <pre class="raw">POST /webhooks/mpesa/c2b   09:58:22
{"TransactionType":"Pay Bill","TransID":"UCB0CD6E8H","TransTime":"20261218095822",
 "TransAmount":"12500.00","BusinessShortCode":"4123456","BillRefNumber":"INV-2043",
 "MSISDN":"254712345678","FirstName":"John","MiddleName":"Mwangi","LastName":"Karanja"}

POST /webhooks/mpesa/c2b   09:58:24   identical body, same TransID</pre>
      <div class="msgfoot">Safaricom re-sends a callback when it does not get a clean 200 reply, so the same payment lands twice. TransID is the same, so the second copy is dropped and 12,500 appears once.</div>
    </div>

    <div class="msg">
      <div class="msgh"><div class="msgtitle">Bank SMS &middot; M-Pesa settlement lump sum</div><span class="vchip vno">already counted &middot; excluded</span></div>
      <pre class="raw">Equity Bank: KES 452,300.00 credited to your account 0170***123 on 18/12/2026 at 06:12.
Narration: M-PESA SETTLEMENT 17/12/2026. Ref: SETTLE0917.</pre>
      <div class="msgfoot">This is yesterday's till and Paybill money, already recorded one payment at a time. Counting it again would add thousands that never arrived. Any bank line reading M-PESA SETTLEMENT or MPESA COLLECTION is a transfer of your own money, not new income.</div>
    </div>

    <div class="msg">
      <div class="msgh"><div class="msgtitle">M-Pesa SMS &middot; send money, repeated in the statement</div><span class="vchip vno">same code &middot; counted once</span></div>
      <pre class="raw">TCD4QT9L7M Confirmed. Ksh1,500.00 received from MARY WANJIKU NJERI 254720556677
on 18/12/26 at 9:14 AM. New M-PESA balance is Ksh6,412.00. Transaction cost, Ksh0.00.

statement CSV  18/12/2026,TCD4QT9L7M,1500.00,SEND MONEY,MARY WANJIKU NJERI</pre>
      <div class="msgfoot">Personal sends never fire a webhook, so they come in by SMS and then again in the statement export you download. Both carry TCD4QT9L7M, so they resolve to one row and 1,500 is counted once.</div>
    </div>
  </div>

  <div class="vbox">
    <div class="vlab">Check a code a customer sent you</div>
    <div class="vhint">Matched against payments your business actually received &mdash; not against a forwarded screenshot</div>
    <div class="vrow">
      <input id="vIn" class="vinput" placeholder="e.g. UCB0CD6E8H" autocomplete="off">
      <button id="vBtn" class="pv-btn" type="button">Verify</button>
    </div>
    <div id="vOut"></div>
  </div>
</div>
<script>
(function(){
  var CH={paybill:{lab:'PAYBILL',name:'Paybill'},till:{lab:'TILL',name:'Buy goods'},pochi:{lab:'POCHI',name:'Pochi la Biashara'},send:{lab:'SEND',name:'Send money'},bank:{lab:'BANK',name:'Bank transfer'}};
  var ML=['Jan','Feb','Mar','Apr','May','Jun','Jul','Aug','Sep','Oct','Nov','Dec'];
  var MONTHS=[412000,388000,455000,501000,478000,529000,604000,588000,641000,672000,715000,268000];
  var CUR=11;
  var nf=new Intl.NumberFormat('en-KE');
  var uidc=0, ignored=3, pinned=CUR;
  function esc(s){return String(s==null?'':s).replace(/[&<>"]/g,function(c){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c];});}
  function pad(n){return n<10?'0'+n:''+n;}
  function money(n){return 'KES '+nf.format(Math.round(n));}
  function pb(code,time,amt,ref,msisdn,f,m,l){
    return {TransactionType:'Pay Bill',TransID:code,TransTime:time,TransAmount:amt,BusinessShortCode:'4123456',BillRefNumber:ref,InvoiceNumber:'',OrgAccountBalance:'842300.00',ThirdPartyTransID:'',MSISDN:msisdn,FirstName:f,MiddleName:m,LastName:l};
  }
  function bg(code,time,amt,msisdn){
    return {TransactionType:'Buy Goods and Services',TransID:code,TransTime:time,TransAmount:amt,BusinessShortCode:'5312001',BillRefNumber:'',InvoiceNumber:'',OrgAccountBalance:'156400.00',ThirdPartyTransID:'',MSISDN:msisdn,FirstName:'',MiddleName:'',LastName:''};
  }
  var SRC_C2B='Daraja C2B confirmation webhook';
  var ledger=[
    {t:'11:42',payer:'Njeri Traders Ltd',ch:'bank',code:'EQX26121800192',amount:38500,ref:'INV-2051',msisdn:'n/a',source:'Bank transaction webhook',
     raw:{event:'transaction.posted',bank:'Equity',reference:'EQX26121800192',value_date:'2026-12-18',credit:38500,currency:'KES',narration:'RTGS INWARD - NJERI TRADERS LTD',remitter:'Njeri Traders Ltd'}},
    {t:'10:31',payer:'Grace Achieng Odhiambo',ch:'till',code:'SJN1A2B3C4',amount:2300,ref:'',msisdn:'254733111222',source:SRC_C2B,note:'Matched by the code the customer showed at the counter',
     raw:bg('SJN1A2B3C4','20261218103105','2300.00','254733111222')},
    {t:'10:03',payer:'Peter Kamau Njoroge',ch:'pochi',code:'TCD8XYZ21K',amount:950,ref:'',msisdn:'254701998877',source:'M-Pesa Business Hub statement sync',note:'No order attached to this wallet payment yet',
     raw:{source:'business_statement',wallet:'Pochi la Biashara',TransID:'TCD8XYZ21K',TransTime:'20261218100305',paid_by:'PETER KAMAU NJOROGE',MSISDN:'254701998877',TransAmount:'950.00'}},
    {t:'09:58',payer:'John Mwangi Karanja',ch:'paybill',code:'UCB0CD6E8H',amount:12500,ref:'INV-2043',msisdn:'254712345678',source:SRC_C2B,note:'Callback arrived twice, same TransID - counted once',
     raw:pb('UCB0CD6E8H','20261218095822','12500.00','INV-2043','254712345678','John','Mwangi','Karanja')},
    {t:'09:14',payer:'Mary Wanjiku Njeri',ch:'send',code:'TCD4QT9L7M',amount:1500,ref:'',msisdn:'254720556677',source:'M-Pesa statement / SMS parse',note:'Seen in an SMS and again in the statement export - counted once',
     raw:{source:'statement_sync',type:'Send Money',TransID:'TCD4QT9L7M',TransTime:'20261218091440',from:'MARY WANJIKU NJERI',MSISDN:'254720556677',TransAmount:'1500.00'}},
    {t:'08:47',payer:'Samuel Ochieng Otieno',ch:'paybill',code:'UCB0CC92K1',amount:6400,ref:'INV-2042',msisdn:'254711987654',source:SRC_C2B,
     raw:pb('UCB0CC92K1','20261218084711','6400.00','INV-2042','254711987654','Samuel','Ochieng','Otieno')},
    {t:'08:22',payer:'Faith Muthoni Wambui',ch:'paybill',code:'UCB0CC11A7',amount:32000,ref:'INV-2038',msisdn:'254799334411',source:SRC_C2B,
     raw:pb('UCB0CC11A7','20261218082203','32000.00','INV-2038','254799334411','Faith','Muthoni','Wambui')},
    {t:'07:55',payer:'',ch:'till',code:'SJN1A1B9D2',amount:1800,ref:'',msisdn:'254708112233',source:SRC_C2B,note:'Till callbacks often arrive without a name - match by amount and time, or by the code at the counter',
     raw:bg('SJN1A1B9D2','20261218075548','1800.00','254708112233')}
  ];
  ledger.forEach(function(r){r.u=++uidc;});
  var activeFilter='all';
  var openSet=new Set();
  var tb=document.getElementById('tb'),chipsEl=document.getElementById('chips'),vIn=document.getElementById('vIn'),vOut=document.getElementById('vOut'),sel=document.getElementById('simCh');
  var barsEl=document.getElementById('bars'),noteEl=document.getElementById('note');

  function drawChips(){
    var items=[['all','All'],['paybill','Paybill'],['till','Buy goods'],['pochi','Pochi'],['send','Send money'],['bank','Bank']];
    chipsEl.innerHTML=items.map(function(c){
      var n=c[0]==='all'?ledger.length:ledger.filter(function(r){return r.ch===c[0];}).length;
      return '<button type="button" class="chip '+(activeFilter===c[0]?'on':'')+'" data-k="'+c[0]+'">'+c[1]+' <span style="opacity:.6">'+n+'</span></button>';
    }).join('');
  }
  function rowHtml(r){
    var payer=r.payer?'<td class="payer">'+esc(r.payer)+'</td>':'<td class="payer muted">Not provided</td>';
    var main='<tr class="main '+(r.fresh?'fresh':'')+'" data-u="'+r.u+'"><td class="t">'+r.t+'</td>'+payer+
      '<td><span class="chb">'+CH[r.ch].lab+'</span></td><td class="code">'+esc(r.code)+'</td>'+
      '<td class="amt">'+nf.format(r.amount)+'</td></tr>';
    if(!openSet.has(r.u))return main;
    var det='<tr class="detail"><td colspan="5"><div class="dgrid">'+
      '<div class="dcell"><span>Source</span>'+esc(r.source)+'</div>'+
      '<div class="dcell"><span>Reference</span>'+(r.ref?esc(r.ref):'none supplied')+'</div>'+
      '<div class="dcell"><span>MSISDN</span>'+esc(r.msisdn||'n/a')+'</div>'+
      '<div class="dcell"><span>Note</span>'+esc(r.note||'-')+'</div>'+
      '</div><pre class="raw">'+esc(JSON.stringify(r.raw,null,2))+'</pre></td></tr>';
    return main+det;
  }
  function drawChart(){
    var max=Math.max.apply(null,MONTHS);
    barsEl.innerHTML=MONTHS.map(function(v,i){
      return '<div class="barcol" data-i="'+i+'" role="img" aria-label="'+ML[i]+' 2026: '+nf.format(v)+'" title="'+ML[i]+' 2026 &middot; '+nf.format(v)+'"><div class="bar'+(i===CUR?' barcur':'')+'" style="height:'+(v/max*100).toFixed(1)+'%"></div></div>';
    }).join('');
    document.getElementById('xax').innerHTML=ML.map(function(m,i){
      return '<div style="'+(i===CUR?'color:var(--color-text-primary);font-weight:600':'')+'">'+m+'</div>';
    }).join('');
    setRead(pinned);
  }
  function setRead(i){
    document.getElementById('readout').textContent=ML[i]+' 2026 \u00b7 '+money(MONTHS[i]);
  }
  function drawMix(){
    var order=['paybill','till','pochi','send','bank'];
    var tot=order.reduce(function(s,k){return s+ledger.filter(function(r){return r.ch===k;}).reduce(function(a,r){return a+r.amount;},0);},0);
    document.getElementById('mix').innerHTML=order.map(function(k){
      var sum=ledger.filter(function(r){return r.ch===k;}).reduce(function(a,r){return a+r.amount;},0);
      var pc=tot?Math.round(sum/tot*100):0;
      return '<div class="mixrow"><div class="mixlab">'+CH[k].name+'</div><div class="track"><i style="width:'+pc+'%"></i></div><div class="mixval">'+nf.format(sum)+'</div></div>';
    }).join('');
  }
  function render(){
    var rows=ledger.filter(function(r){return activeFilter==='all'||r.ch===activeFilter;});
    if(!rows.length){tb.innerHTML='<tr><td colspan="5" style="padding:22px;text-align:center;color:var(--color-text-tertiary)">No payments on this channel yet</td></tr>';}
    else{tb.innerHTML=rows.map(rowHtml).join('');}
    var today=ledger.reduce(function(s,r){return s+r.amount;},0);
    document.getElementById('tToday').textContent=money(today);
    document.getElementById('tTodaySub').textContent=ledger.length+' payments \u00b7 18 Dec 2026';
    document.getElementById('tMonth').textContent=money(MONTHS[CUR]);
    document.getElementById('tYear').textContent=money(MONTHS.reduce(function(a,b){return a+b;},0));
    document.getElementById('ign').textContent=ignored+' duplicate messages ignored today';
    drawChips();drawMix();drawChart();
    ledger.forEach(function(r){r.fresh=false;});
    if(typeof _reportHeight==='function')_reportHeight();
  }
  chipsEl.addEventListener('click',function(e){
    var b=e.target.closest?e.target.closest('.chip'):null; if(!b)return;
    activeFilter=b.getAttribute('data-k'); render();
  });
  tb.addEventListener('click',function(e){
    var tr=e.target.closest?e.target.closest('tr.main'):null; if(!tr)return;
    var u=+tr.getAttribute('data-u');
    if(openSet.has(u)){openSet.delete(u);}else{openSet.add(u);}
    render();
  });
  barsEl.addEventListener('mouseover',function(e){var c=e.target.closest?e.target.closest('.barcol'):null;if(c)setRead(+c.getAttribute('data-i'));});
  barsEl.addEventListener('mouseleave',function(){setRead(pinned);});
  barsEl.addEventListener('click',function(e){var c=e.target.closest?e.target.closest('.barcol'):null;if(c){pinned=+c.getAttribute('data-i');setRead(pinned);}});

  var NAMES=['Alice Nyambura Githinji','Dennis Mutua Kilonzo','Eunice Adhiambo Owino','Victor Njuguna Kariuki','Winnie Chebet Rotich','Hassan Abdi Mohamed','Lucy Wairimu Kariuki','Brian Otieno Ouma','Caroline Mueni Musyoka'];
  var AMTS=[250,500,750,1200,1850,2500,3900,5200,7800,15400];
  var AL='ABCDEFGHJKLMNPQRSTUVWXYZ123456789';
  function rnd(n){var s='';for(var i=0;i<n;i++){s+=AL[Math.floor(Math.random()*AL.length)];}return s;}
  function genCode(ch){
    if(ch==='paybill')return 'UCB0C'+rnd(5);
    if(ch==='till')return 'SJN1A'+rnd(5);
    if(ch==='pochi'||ch==='send')return 'TCD'+rnd(7);
    return 'EQX2612'+Math.floor(10000+Math.random()*89999);
  }
  function tsNow(){var d=new Date();return ''+d.getFullYear()+pad(d.getMonth()+1)+pad(d.getDate())+pad(d.getHours())+pad(d.getMinutes())+pad(d.getSeconds());}
  function simulate(){
    var opts=['paybill','paybill','till','pochi','send','bank'];
    var ch=sel.value==='random'?opts[Math.floor(Math.random()*opts.length)]:sel.value;
    var nm=NAMES[Math.floor(Math.random()*NAMES.length)];
    var parts=nm.split(' ');
    var amt=AMTS[Math.floor(Math.random()*AMTS.length)];
    var now=new Date(),T=tsNow(),t=pad(now.getHours())+':'+pad(now.getMinutes());
    var ms='2547'+Math.floor(10000000+Math.random()*89999999);
    var code=genCode(ch);
    if(Math.random()<0.14&&ledger.length){
      var c=ledger[Math.floor(Math.random()*ledger.length)];
      ignored++;
      noteEl.textContent='Dropped a repeat of '+c.code+' from '+CH[c.ch].name+' \u2014 same code already received, so it is not counted again.';
      document.getElementById('ign').textContent=ignored+' duplicate messages ignored today';
      if(typeof _reportHeight==='function')_reportHeight();
      return;
    }
    var r={u:++uidc,t:t,payer:nm,ch:ch,amount:amt,ref:'',fresh:true,note:'',code:code,source:SRC_C2B,msisdn:ms,raw:{}};
    if(ch==='paybill'){
      r.ref='INV-'+Math.floor(2050+Math.random()*400);
      r.raw=pb(code,T,amt.toFixed(2),r.ref,ms,parts[0],parts[1]||'',parts.slice(2).join(' '));
    }else if(ch==='till'){
      r.raw=bg(code,T,amt.toFixed(2),ms);
      r.note='Till has no account reference - payer name is not sent by M-Pesa';
    }else if(ch==='pochi'){
      r.source='M-Pesa Business Hub statement sync';
      r.raw={source:'business_statement',wallet:'Pochi la Biashara',TransID:code,TransTime:T,paid_by:nm.toUpperCase(),MSISDN:ms,TransAmount:amt.toFixed(2)};
    }else if(ch==='send'){
      r.source='M-Pesa statement / SMS parse';
      r.raw={source:'statement_sync',type:'Send Money',TransID:code,TransTime:T,from:nm.toUpperCase(),MSISDN:ms,TransAmount:amt.toFixed(2)};
    }else{
      r.source='Bank transaction webhook'; r.ref='INV-'+Math.floor(2050+Math.random()*400);
      r.raw={event:'transaction.posted',bank:'Equity',reference:code,value_date:'2026-12-18',credit:amt,currency:'KES',narration:'RTGS INWARD - '+nm.toUpperCase(),remitter:nm};
    }
    ledger.unshift(r);
    MONTHS[CUR]+=amt;
    noteEl.textContent='';
    activeFilter='all';
    render();
  }
  document.getElementById('simBtn').addEventListener('click',simulate);

  function verify(){
    var q=vIn.value.trim().toUpperCase().replace(/\s+/g,'');
    if(!q){vOut.innerHTML='';return;}
    var m=ledger.filter(function(r){return r.code.toUpperCase()===q;})[0];
    if(!m){
      vOut.innerHTML='<div class="vcard" style="border-color:var(--color-border-error)"><div class="vch" style="color:var(--color-error)">No record in your ledger</div><div class="vcb">Nothing has arrived with code <b>'+esc(q)+'</b> on your Paybill, till, Pochi, send-money or bank feeds.</div><div class="vcn">Do not release goods on this code. It may be mistyped, belong to another merchant\'s statement, or come from a forged SMS screenshot. Check M-Pesa Business Hub or the bank statement directly.</div></div>';
    }else{
      vOut.innerHTML='<div class="vcard" style="border-color:var(--color-border-success)"><div class="vch" style="color:var(--color-success)">Received &mdash; in your ledger</div><div class="vcb"><b>'+esc(m.payer||'Name not provided')+'</b> &middot; '+CH[m.ch].name+' &middot; '+money(m.amount)+' &middot; '+m.t+' &middot; '+(m.ref?esc(m.ref):'no reference')+'</div><div class="vcn">Source: '+esc(m.source)+'.</div></div>';
    }
    if(typeof _reportHeight==='function')_reportHeight();
  }
  document.getElementById('vBtn').addEventListener('click',verify);
  vIn.addEventListener('keydown',function(e){if(e.key==='Enter'){verify();}});
  render();
})();
</script>
EOF
python3 - <<'PY'
import re
s=open('/home/user/pv/widget2.html').read()
m=re.findall(r'<script>(.*?)</script>', s, re.S)
open('/home/user/pv/w2.js','w').write('\n'.join(m))
print('scripts:',len(m),'chars:',sum(len(x) for x in m))
PY
node --check /home/user/pv/w2.js && echo SYNTAX_OK
messages: 1190
events: 804
Counter({'payment': 804, 'duplicate': 360, 'excluded': 26})
Counter({'statement_mirror': 231, 'callback_retry': 61, 'bank_sms_mirror': 41, 'sms_redelivery': 21, 'settlement_lumpsum': 19, 'bank_webhook_retry': 6, 'bank_charge': 5, 'reversal': 2})
Counter({'webhook': 628, 'sms_gateway': 331, 'statement_import': 231})
csv bytes: 284620
---HEAD---
id,received_at,ingest_source,raw_text
MSG-0001,2026-12-01T06:24:13+03:00,sms_gateway,"TWBRK7N0F0 Confirmed. Ksh700.00 received from WINNIE NJOROGE GITHINJI 254763253242 on 01/12/26 at 6:24 AM. New M-PESA balance is Ksh15,772.46. Transaction cost, Ksh0.00."
MSG-0002,2026-12-01T07:55:47+03:00,webhook,"{""event"":""transaction.posted"",""bank"":""Equity"",""account"":""0170***123"",""reference"":""EQX26120176981"",""value_date"":""2026-12-01"",""posted_time"":""2026-12-01T07:55:45+03:00"",""credit"":11500,""currency"":""KES"",""narration"":""RTGS INWARD - ZAWADI FOODS LTD"",""remitter"":""Zawadi Foods Ltd""}"
MSG-0003
total messages: 1190
by kind: {'mpesa_sms': 264, 'bank_webhook': 47, 'bank_sms': 65, 'c2b': 581, 'statement': 231, 'reversal': 2}
by kind x source: {('mpesa_sms', 'sms_gateway'): 264, ('bank_webhook', 'webhook'): 47, ('bank_sms', 'sms_gateway'): 65, ('c2b', 'webhook'): 581, ('statement', 'statement_import'): 231, ('reversal', 'sms_gateway'): 2}

kept: 804 dropped as dup: 360 excluded: 26
true unique payment events: 804
false merges (deduped a genuinely different payment): 0
duplicates missed: 0

duplicate types recovered:
Counter({'statement_mirror': 231, 'callback_retry': 61, 'bank_sms_mirror': 41, 'sms_redelivery': 20, 'bank_webhook_retry': 6, None: 1})

naive total (every message): 17088594.0
correct total: 8023440.0
excluded amount: 4221964.0
overstatement if no dedupe: 9065154.0

by channel (kept):
  paybill     237    3739450.00
  bank         41    3621000.00
  till        283     240790.00
  pochi       175     229600.00
  send         68     192600.00

hour histogram (top): [(
... (output truncated, click Expand to see full output
cd /home/user/pv && python3 - <<'PY'
import csv,json,re,datetime as dt
from collections import Counter,defaultdict
rows=list(csv.DictReader(open('messages.csv'))); truth=json.load(open('truth.json'))
rev=[r for r in rows if r['raw_text'].startswith('Reverted:')]
tot=0
for r in rev:
    m=re.search(r'Ksh([\d,\.]+)',r['raw_text']); a=float(m.group(1).replace(',','')); tot+=a
    print('reversal', r['id'], m.group(1), r['received_at'])
print('reversal total', tot)
print('net after reversals', 8023440-tot)
# duplicate arrival delay
d=[]
for r in rows:
    t=truth[r['id']]
    if t['kind']=='duplicate' and t['dup_type'] in ('callback_retry','sms_redelivery','bank_webhook_retry'):
        d.append(r['received_at'])
print('n',len(d))
# statement policy visibility
stmt=[r for r in rows if r['ingest_source']=='statement_import']
print('statement rows', len(stmt), 'first', stmt[0]['received_at'], 'last', stmt[-1]['received_at'])
days=Counter(r['received_at'][:10] for r in stmt); print('per day', days.most_common(3))
print('statement arrival hour', Counter(r['received_at'][11:13] for r in stmt).most_common(2))
PY
print('scripts found:', len(m), 'chars:', sum(len(x) for x in m))
PY
node --check /home/user/pv/w.js && echo SYNTAX_OK
