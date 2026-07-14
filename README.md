# adeeb_HealthAi-Widget-for-Home-Health
AI Based Home Health Care Widget

Health AI



How can I help you today?


Apps and websites
Last message Jun 27
Memory
Only you
Purpose & context Adeeb is building an AI-powered home healthcare consulting business in Qatar, operating under two related brands: ADEEBHEALTHAI and HealthAIInvest (healthaiinvest.com). The core offering is an AI consultant for home healthcare services and products, tailored specifically to Qatar's market. Services covered: home nursing and caregiving, medical equipment rental and sales, physiotherapy and rehabilitation, and elderly and special needs care. All content is framed around MoPH licensing requirements, Qatar-specific regions, cultural sensitivities, and QAR pricing. Key contact details used across all builds: WhatsApp: +974 7105 9799 (wa.me format: 97471059799) Email: adeebhealthai@healthaiinvest.com Squarespace site: mustard-rabbit-4wc2.squarespace.com Formspree booking endpoint: https://formspree.io/f/ADEEBHEALTHAIHH01 (needs verification against Formspree dashboard — custom IDs are non-standard) --- Current state Three major web artifacts have been built: ADEEBHEALTHAI standalone site — Full bilingual EN/AR website with RTL Arabic support, AI chatbot (claude-sonnet-4-6), pricing/packages section with monthly/daily billing toggle, interactive appointment booking calendar, and Formspree email backend. HealthAIInvest standalone site — Rebranded identity for healthaiinvest.com, featuring an intake form that precedes the AI chat to personalize responses, a lead-capture prompt triggered after two exchanges, and a simplified contact form. Squarespace-embeddable widget — Self-contained widget combining AI chatbot and booking form in a tabbed layout, scoped under a unique CSS namespace to avoid Squarespace theme conflicts. Designed for injection via a Code Block on a Squarespace Business or Commerce plan page. Standard features across all builds: WhatsApp floating buttons, success/error banners, sending overlay with spinner, and fallback error messages pointing to WhatsApp and email. --- Key learnings & principles Formspree does not support custom-named endpoints (generates random alphanumeric IDs); any custom endpoint string must be verified before going live. Squarespace embeds require careful CSS namespacing to prevent theme style conflicts. Bilingual builds must maintain full RTL layout switching for Arabic, not just text translation. Lead capture and intake forms should precede or follow the AI chat interaction rather than interrupt it, preserving a natural user flow. --- Approach & patterns Visual style: clean and clinical — white and blue palette throughout. All builds prioritize bilingual (EN/AR) support as a baseline requirement, not an add-on. WhatsApp is treated as a primary fallback and contact channel alongside email. AI chat functionality is central to the product experience, not supplementary. --- Tools & resources AI model: claude-sonnet-4-6 (used for the embedded chatbot) Form backend: Formspree Website platform: Squarespace (Business or Commerce plan) Domains/brands: healthaiinvest.com, ADEEBHEALTHAI

Last updated Jul 7

Instructions
Add instructions to tailor Claude’s responses

Files

ADEEB_HEALTHAI Squarespace Embed Widget.html
353 lines

html


ADEEB_HEALTHAI Squarespace Embed Widget.html


<!-- ════════════════════════════════════════════════════════════════
  ADEEB_HEALTHAI — Squarespace Embeddable Widget
  AI Consultant Chatbot + Appointment Booking (combined, tabbed)
 
  HOW TO INSTALL ON SQUARESPACE:
  1. Edit your page → Insert → Code Block
  2. Paste this ENTIRE snippet into the Code Block
  3. Before pasting, set your Formspree Form ID below (search for FORMSPREE_BOOKING)
  4. Save & publish
 
  Requires Squarespace Business or Commerce plan (code injection).
═════════════════════════════════════════════════════════════════ -->
<div id="adeeb-widget-root">
<style>
#adeeb-widget-root{--primary:#1a6fad;--primary-dark:#124f7e;--primary-light:#e8f4fd;--accent:#2aace2;--gray-50:#f8fafc;--gray-100:#f0f4f8;--gray-200:#e2e8f0;--gray-500:#64748b;--gray-700:#334155;--gray-900:#0f172a;--success:#10b981;--error:#ef4444;
  font-family:'Segoe UI',Tahoma,Arial,sans-serif;max-width:760px;margin:0 auto;box-sizing:border-box;}
#adeeb-widget-root *{box-sizing:border-box;}
#adeeb-widget-root .aw-card{background:#fff;border-radius:18px;box-shadow:0 4px 28px rgba(0,0,0,.1);border:1.5px solid var(--gray-200);overflow:hidden;}
#adeeb-widget-root .aw-head{background:linear-gradient(135deg,var(--primary-dark),var(--primary) 60%,var(--accent));padding:16px 20px;display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;}
#adeeb-widget-root .aw-head-left{display:flex;align-items:center;gap:10px;}
#adeeb-widget-root .aw-avatar{width:38px;height:38px;background:rgba(255,255,255,.18);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:18px;flex-shrink:0;}
#adeeb-widget-root .aw-title{color:#fff;font-weight:700;font-size:.95rem;}
#adeeb-widget-root .aw-status{color:rgba(255,255,255,.78);font-size:.72rem;display:flex;align-items:center;gap:5px;}
#adeeb-widget-root .aw-dot{width:6px;height:6px;background:#4ade80;border-radius:50%;display:inline-block;}
#adeeb-widget-root .aw-lang{display:flex;gap:4px;}
#adeeb-widget-root .aw-lang button{padding:4px 10px;border-radius:14px;border:1.5px solid rgba(255,255,255,.4);background:transparent;color:#fff;cursor:pointer;font-size:.7rem;font-weight:600;}
#adeeb-widget-root .aw-lang button.active{background:rgba(255,255,255,.22);border-color:#fff;}
 
#adeeb-widget-root .aw-tabs{display:flex;background:var(--gray-50);border-bottom:1.5px solid var(--gray-200);}
#adeeb-widget-root .aw-tab{flex:1;padding:12px 8px;text-align:center;border:none;background:none;cursor:pointer;font-size:.83rem;font-weight:700;color:var(--gray-500);border-bottom:3px solid transparent;transition:all .2s;}
#adeeb-widget-root .aw-tab.active{color:var(--primary);background:var(--primary-light);border-bottom-color:var(--primary);}
 
#adeeb-widget-root .aw-panel{display:none;}
#adeeb-widget-root .aw-panel.active{display:block;}
 
/* CHAT */
#adeeb-widget-root .aw-quick{padding:10px 16px 2px;display:flex;gap:6px;flex-wrap:wrap;background:#fff;}
#adeeb-widget-root .aw-qbtn{border:1.5px solid var(--primary-light);background:var(--primary-light);color:var(--primary);padding:5px 10px;border-radius:13px;font-size:.72rem;cursor:pointer;font-weight:600;}
#adeeb-widget-root .aw-qbtn:hover{background:var(--primary);color:#fff;}
#adeeb-widget-root .aw-messages{height:330px;overflow-y:auto;padding:16px;display:flex;flex-direction:column;gap:11px;background:var(--gray-50);}
#adeeb-widget-root .aw-msg{display:flex;gap:8px;align-items:flex-end;max-width:88%;}
#adeeb-widget-root .aw-msg.ai{align-self:flex-start;}
#adeeb-widget-root .aw-msg.user{align-self:flex-end;flex-direction:row-reverse;}
#adeeb-widget-root .aw-mavatar{width:26px;height:26px;border-radius:50%;background:var(--primary-light);display:flex;align-items:center;justify-content:center;font-size:12px;flex-shrink:0;}
#adeeb-widget-root .aw-msg.user .aw-mavatar{background:var(--accent);}
#adeeb-widget-root .aw-bubble{padding:10px 13px;border-radius:16px;font-size:.85rem;line-height:1.5;}
#adeeb-widget-root .aw-msg.ai .aw-bubble{background:#fff;border:1px solid var(--gray-200);color:var(--gray-900);border-bottom-left-radius:4px;}
#adeeb-widget-root .aw-msg.user .aw-bubble{background:linear-gradient(135deg,var(--primary),var(--accent));color:#fff;border-bottom-right-radius:4px;}
#adeeb-widget-root .aw-bubble.ar{direction:rtl;text-align:right;}
#adeeb-widget-root .aw-typing{display:flex;gap:4px;padding:8px 10px;}
#adeeb-widget-root .aw-typing span{width:6px;height:6px;background:var(--gray-500);border-radius:50%;animation:awBounce 1.2s infinite;}
#adeeb-widget-root .aw-typing span:nth-child(2){animation-delay:.2s;}
#adeeb-widget-root .aw-typing span:nth-child(3){animation-delay:.4s;}
@keyframes awBounce{0%,60%,100%{transform:translateY(0)}30%{transform:translateY(-5px)}}
#adeeb-widget-root .aw-input-row{padding:12px 14px;border-top:1.5px solid var(--gray-200);display:flex;gap:8px;align-items:flex-end;background:#fff;}
#adeeb-widget-root .aw-textarea{flex:1;border:1.5px solid var(--gray-200);border-radius:12px;padding:10px 13px;font-size:.85rem;resize:none;outline:none;min-height:42px;max-height:110px;font-family:inherit;}
#adeeb-widget-root .aw-textarea:focus{border-color:var(--accent);}
#adeeb-widget-root .aw-textarea.ar{direction:rtl;}
#adeeb-widget-root .aw-send{background:linear-gradient(135deg,var(--primary),var(--accent));color:#fff;border:none;width:42px;height:42px;border-radius:12px;cursor:pointer;font-size:1rem;flex-shrink:0;}
#adeeb-widget-root .aw-send:disabled{opacity:.5;cursor:not-allowed;}
 
/* BOOKING */
#adeeb-widget-root .aw-book{padding:18px;}
#adeeb-widget-root .aw-success{display:none;background:#ecfdf5;border:1.5px solid #6ee7b7;border-radius:10px;padding:12px 16px;margin-bottom:14px;color:#065f46;font-weight:600;font-size:.82rem;}
#adeeb-widget-root .aw-success.show{display:block;}
#adeeb-widget-root .aw-error{display:none;background:#fef2f2;border:1.5px solid #fca5a5;border-radius:10px;padding:11px 14px;margin-bottom:12px;color:#991b1b;font-size:.8rem;}
#adeeb-widget-root .aw-error.show{display:block;}
#adeeb-widget-root .aw-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin-bottom:6px;}
#adeeb-widget-root .aw-grid.full{grid-template-columns:1fr;}
#adeeb-widget-root .aw-fg{display:flex;flex-direction:column;gap:5px;}
#adeeb-widget-root .aw-fg.span2{grid-column:span 2;}
#adeeb-widget-root .aw-fg label{font-size:.78rem;font-weight:700;color:var(--gray-700);}
#adeeb-widget-root .aw-fg label .req{color:var(--error);}
#adeeb-widget-root .aw-fg input,#adeeb-widget-root .aw-fg select,#adeeb-widget-root .aw-fg textarea{border:1.5px solid var(--gray-200);border-radius:9px;padding:9px 11px;font-size:.83rem;font-family:inherit;outline:none;}
#adeeb-widget-root .aw-fg input:focus,#adeeb-widget-root .aw-fg select:focus,#adeeb-widget-root .aw-fg textarea:focus{border-color:var(--accent);}
#adeeb-widget-root .aw-fg textarea{resize:vertical;min-height:60px;}
#adeeb-widget-root .aw-cal{margin-top:16px;}
#adeeb-widget-root .aw-cal-head{display:flex;align-items:center;justify-content:space-between;margin-bottom:10px;}
#adeeb-widget-root .aw-cal-head h4{font-size:.85rem;font-weight:700;color:var(--primary-dark);margin:0;}
#adeeb-widget-root .aw-cal-nav{background:var(--primary-light);border:none;width:26px;height:26px;border-radius:7px;cursor:pointer;color:var(--primary);font-size:.9rem;}
#adeeb-widget-root .aw-cal-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:3px;}
#adeeb-widget-root .aw-cal-dname{text-align:center;font-size:.64rem;font-weight:700;color:var(--gray-500);padding:3px 0;}
#adeeb-widget-root .aw-cal-day{text-align:center;padding:6px 2px;border-radius:7px;font-size:.76rem;cursor:pointer;border:1.5px solid transparent;}
#adeeb-widget-root .aw-cal-day.empty{cursor:default;}
#adeeb-widget-root .aw-cal-day.past{color:var(--gray-200);cursor:not-allowed;}
#adeeb-widget-root .aw-cal-day.avail:hover{background:var(--primary-light);border-color:var(--accent);color:var(--primary);}
#adeeb-widget-root .aw-cal-day.sel{background:var(--primary);color:#fff;font-weight:700;}
#adeeb-widget-root .aw-cal-day.today{border-color:var(--accent);font-weight:700;}
#adeeb-widget-root .aw-slots{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;margin-top:14px;}
#adeeb-widget-root .aw-slot{padding:7px 3px;border:1.5px solid var(--gray-200);border-radius:7px;text-align:center;font-size:.71rem;cursor:pointer;font-weight:600;}
#adeeb-widget-root .aw-slot:hover{border-color:var(--accent);background:var(--primary-light);color:var(--primary);}
#adeeb-widget-root .aw-slot.sel{background:var(--primary);border-color:var(--primary);color:#fff;}
#adeeb-widget-root .aw-slot.unavail{background:var(--gray-100);color:var(--gray-200);cursor:not-allowed;}
#adeeb-widget-root .aw-seldt{margin-top:10px;padding:9px 12px;background:var(--primary-light);border-radius:9px;font-size:.78rem;color:var(--primary-dark);font-weight:700;display:none;}
#adeeb-widget-root .aw-seldt.show{display:block;}
#adeeb-widget-root .aw-submit{width:100%;padding:12px;background:linear-gradient(135deg,var(--primary),var(--accent));color:#fff;border:none;border-radius:11px;font-size:.88rem;font-weight:700;cursor:pointer;margin-top:16px;}
#adeeb-widget-root .aw-submit:disabled{opacity:.6;cursor:not-allowed;}
#adeeb-widget-root .aw-overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,.4);z-index:999999;align-items:center;justify-content:center;}
#adeeb-widget-root .aw-overlay.show{display:flex;}
#adeeb-widget-root .aw-overlay-box{background:#fff;border-radius:14px;padding:24px 30px;text-align:center;}
#adeeb-widget-root .aw-spinner{width:32px;height:32px;border:4px solid var(--primary-light);border-top-color:var(--primary);border-radius:50%;animation:awSpin .8s linear infinite;margin:0 auto 10px;}
@keyframes awSpin{to{transform:rotate(360deg)}}
#adeeb-widget-root .aw-foot-note{text-align:center;font-size:.7rem;color:var(--gray-500);padding:10px 16px;}
@media(max-width:480px){
  #adeeb-widget-root .aw-grid{grid-template-columns:1fr;}
  #adeeb-widget-root .aw-fg.span2{grid-column:span 1;}
  #adeeb-widget-root .aw-slots{grid-template-columns:repeat(3,1fr);}
}
</style>
 
<div class="aw-overlay" id="awOverlay"><div class="aw-overlay-box"><div class="aw-spinner"></div><p style="font-weight:600;color:#334155;font-size:.85rem" id="awOverlayText">Sending...</p></div></div>
 
<div class="aw-card">
  <div class="aw-head">
    <div class="aw-head-left">
      <div class="aw-avatar">🏥</div>
      <div>
        <div class="aw-title">ADEEB HealthAI</div>
        <div class="aw-status"><span class="aw-dot"></span><span id="awStatusText">Online · AI Consultant</span></div>
      </div>
    </div>
    <div class="aw-lang">
      <button class="active" onclick="awSetLang('en')">EN</button>
      <button onclick="awSetLang('ar')">عربي</button>
    </div>
  </div>
 
  <div class="aw-tabs">
    <button class="aw-tab active" id="awTabChatBtn" onclick="awSwitchTab('chat')">💬 AI Consultant</button>
    <button class="aw-tab" id="awTabBookBtn" onclick="awSwitchTab('book')">📅 Book Appointment</button>
  </div>
 
  <!-- CHAT PANEL -->
  <div class="aw-panel active" id="awPanelChat">
    <div class="aw-quick">
      <button class="aw-qbtn" onclick="awQuickSend('I need a home nurse for post-surgery care')">🏠 Post-surgery nurse</button>
      <button class="aw-qbtn" onclick="awQuickSend('Wheelchair rental in Qatar')">🦽 Wheelchair rental</button>
      <button class="aw-qbtn" onclick="awQuickSend('Home physiotherapy for stroke patient')">💪 Stroke rehab</button>
      <button class="aw-qbtn" onclick="awQuickSend('Long-term elderly care at home')">👴 Elderly care</button>
    </div>
    <div class="aw-messages" id="awMessages"></div>
    <div class="aw-input-row">
      <textarea class="aw-textarea" id="awInput" rows="1" placeholder="Describe your healthcare need..." onkeydown="awHandleKey(event)" oninput="awAutoResize(this)"></textarea>
      <button class="aw-send" id="awSendBtn" onclick="awSendMessage()">➤</button>
    </div>
  </div>
 
  <!-- BOOKING PANEL -->
  <div class="aw-panel" id="awPanelBook">
    <div class="aw-book">
      <div class="aw-success" id="awBookSuccess">✅ Appointment request sent! We'll confirm within 2 hours via phone/WhatsApp.</div>
      <div class="aw-error" id="awBookError"></div>
 
      <div class="aw-grid">
        <div class="aw-fg"><label>Full Name <span class="req">*</span></label><input type="text" id="awName" placeholder="e.g. Ahmed Al-Mansoori"/></div>
        <div class="aw-fg"><label>Phone / WhatsApp <span class="req">*</span></label><input type="tel" id="awPhone" placeholder="+974 5XXX XXXX"/></div>
        <div class="aw-fg"><label>Email Address</label><input type="email" id="awEmail" placeholder="your@email.com"/></div>
        <div class="aw-fg"><label>Service Needed <span class="req">*</span></label>
          <select id="awService"><option value="">Select...</option><option>Home Nursing & Caregiving</option><option>Medical Equipment Rental</option><option>Medical Equipment Purchase</option><option>Physiotherapy & Rehabilitation</option><option>Elderly Care</option><option>Special Needs Care</option><option>Other / Not Sure</option></select>
        </div>
        <div class="aw-fg"><label>Patient Age</label><input type="number" id="awAge" placeholder="e.g. 65" min="0" max="120"/></div>
        <div class="aw-fg"><label>Area in Qatar <span class="req">*</span></label>
          <select id="awArea"><option value="">Select...</option><option>Doha</option><option>Al Rayyan</option><option>Al Wakrah</option><option>Al Khor</option><option>Mesaieed</option><option>Al Daayen</option><option>Umm Salal</option><option>Other</option></select>
        </div>
        <div class="aw-fg span2"><label>Brief Description</label><textarea id="awDesc" placeholder="e.g. Post-knee surgery, needs daily wound dressing..."></textarea></div>
      </div>
 
      <div class="aw-cal">
        <div class="aw-cal-head"><button class="aw-cal-nav" onclick="awChangeMonth(-1)">‹</button><h4 id="awCalMonthYear"></h4><button class="aw-cal-nav" onclick="awChangeMonth(1)">›</button></div>
        <div class="aw-cal-grid" id="awCalGrid"></div>
      </div>
      <div class="aw-slots" id="awTimeSlots"></div>
      <div class="aw-seldt" id="awSelectedDT"></div>
 
      <button class="aw-submit" id="awBookBtn" onclick="awSubmitBooking()">📅 Confirm Appointment Request</button>
    </div>
  </div>
 
  <div class="aw-foot-note">🔒 Your information is sent securely to ADEEB_HEALTHAI · Qatar</div>
</div>
</div>
 
<script>
(function(){
// ═══ CONFIG — EDIT THESE ═══
var FORMSPREE_BOOKING = 'https://formspree.io/f/YOUR_FORM_ID'; // ← paste your Formspree Form ID here
var CONTACT_EMAIL = 'adeeb_healthai@healthaiinvest.com';
var WA_NUMBER = '97471059799';
// ════════════════════════════
 
var awMessages=[], awLang='en', awTyping=false;
 
window.awSwitchTab=function(t){
  document.getElementById('awTabChatBtn').classList.toggle('active',t==='chat');
  document.getElementById('awTabBookBtn').classList.toggle('active',t==='book');
  document.getElementById('awPanelChat').classList.toggle('active',t==='chat');
  document.getElementById('awPanelBook').classList.toggle('active',t==='book');
  if(t==='book') awRenderCalendar();
};
 
// ─── AI CHAT ───
var SYSTEM_PROMPT="You are ADEEB, a professional and empathetic AI home healthcare consultant for Qatar's home healthcare market. You speak English and Arabic fluently.\nExpertise: Home Nursing & Caregiving, Medical Equipment Rental/Sales, Physiotherapy & Rehabilitation, Elderly & Special Needs Care.\nQatar context: MoPH-licensed providers, cultural sensitivities (female caregivers, privacy, family involvement), costs in QAR, all Qatar regions.\nStyle: warm, professional, concise (3-6 sentences or bullets), ask 1-2 follow-ups if needed, never diagnose, respond in Arabic if user writes Arabic.";
 
var GREET={
  en:"Hello! I'm **ADEEB**, your AI home healthcare consultant for Qatar. 👋\n\nI can help with:\n• 👩‍⚕️ Home nursing & caregiving\n• 🦽 Medical equipment rental/sales\n• 💪 Physiotherapy & rehabilitation\n• 👴 Elderly & special needs care\n\nTell me about your healthcare need and I'll guide you.",
  ar:"أهلاً وسهلاً! أنا **أديب**، مستشارك الذكي للرعاية الصحية المنزلية في قطر. 👋\n\nيمكنني مساعدتك في:\n• 👩‍⚕️ التمريض المنزلي والرعاية\n• 🦽 تأجير وبيع الأجهزة الطبية\n• 💪 العلاج الطبيعي وإعادة التأهيل\n• 👴 رعاية كبار السن وذوي الاحتياجات الخاصة\n\nأخبرني عن احتياجك وسأرشدك."
};
 
window.awSetLang=function(lang){
  awLang=lang;
  var btns=document.querySelectorAll('#adeeb-widget-root .aw-lang button');
  btns[0].classList.toggle('active',lang==='en');
  btns[1].classList.toggle('active',lang==='ar');
  document.getElementById('awInput').classList.toggle('ar',lang==='ar');
  awMessages=[]; document.getElementById('awMessages').innerHTML='';
  awAddMessage('ai',GREET[lang]);
};
 
window.awQuickSend=function(t){document.getElementById('awInput').value=t;awSendMessage();};
window.awHandleKey=function(e){if(e.key==='Enter'&&!e.shiftKey){e.preventDefault();awSendMessage();}};
window.awAutoResize=function(el){el.style.height='auto';el.style.height=Math.min(el.scrollHeight,110)+'px';};
 
function awAddMessage(role,text){
  var c=document.getElementById('awMessages');
  var isAr=awLang==='ar'||/[\u0600-\u06FF]/.test(text);
  var d=document.createElement('div'); d.className='aw-msg '+role;
  var av=document.createElement('div'); av.className='aw-mavatar'; av.textContent=role==='ai'?'🤖':'👤';
  var b=document.createElement('div'); b.className='aw-bubble'+(isAr&&role==='ai'?' ar':'');
  b.innerHTML=text.replace(/\*\*(.*?)\*\*/g,'<strong>$1</strong>').replace(/\n/g,'<br/>').replace(/•/g,'&bull;');
  d.appendChild(av); d.appendChild(b); c.appendChild(d); c.scrollTop=c.scrollHeight;
}
function awShowTyping(){
  var c=document.getElementById('awMessages');
  var d=document.createElement('div'); d.className='aw-msg ai'; d.id='awTypingInd';
  d.innerHTML='<div class="aw-mavatar">🤖</div><div class="aw-bubble"><div class="aw-typing"><span></span><span></span><span></span></div></div>';
  c.appendChild(d); c.scrollTop=c.scrollHeight;
}
function awHideTyping(){var t=document.getElementById('awTypingInd'); if(t) t.remove();}
 
window.awSendMessage=async function(){
  var inp=document.getElementById('awInput'); var text=inp.value.trim();
  if(!text||awTyping) return;
  inp.value=''; inp.style.height='auto';
  awAddMessage('user',text); awMessages.push({role:'user',content:text});
  awTyping=true; document.getElementById('awSendBtn').disabled=true; awShowTyping();
  try{
    var res=await fetch('https://api.anthropic.com/v1/messages',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify({model:'claude-sonnet-4-6',max_tokens:1000,system:SYSTEM_PROMPT,messages:awMessages})});
    var data=await res.json(); awHideTyping();
    var reply=(data.content&&data.content[0]&&data.content[0].text)||"Sorry, I couldn't process that. Please try again.";
    awMessages.push({role:'assistant',content:reply}); awAddMessage('ai',reply);
  }catch(e){ awHideTyping(); awAddMessage('ai', awLang==='ar'?'عذراً، حدث خطأ. يرجى المحاولة مرة أخرى.':'Sorry, there was an error. Please try again.'); }
  awTyping=false; document.getElementById('awSendBtn').disabled=false;
};
 
// ─── CALENDAR ───
var awCalDate=new Date(), awSelDate=null, awSelTime=null;
var AW_TIMES=['7:00 AM','8:00 AM','9:00 AM','10:00 AM','11:00 AM','12:00 PM','1:00 PM','2:00 PM','3:00 PM','4:00 PM','5:00 PM','6:00 PM'];
var AW_UNAVAIL=[2,5];
 
function awRenderCalendar(){
  var MONTHS=['January','February','March','April','May','June','July','August','September','October','November','December'];
  var y=awCalDate.getFullYear(), m=awCalDate.getMonth();
  document.getElementById('awCalMonthYear').textContent=MONTHS[m]+' '+y;
  var g=document.getElementById('awCalGrid'); g.innerHTML='';
  ['Sun','Mon','Tue','Wed','Thu','Fri','Sat'].forEach(function(d){var e=document.createElement('div');e.className='aw-cal-dname';e.textContent=d;g.appendChild(e);});
  var first=new Date(y,m,1).getDay();
  for(var i=0;i<first;i++){var e=document.createElement('div');e.className='aw-cal-day empty';g.appendChild(e);}
  var days=new Date(y,m+1,0).getDate(); var today=new Date(); today.setHours(0,0,0,0);
  for(var d=1;d<=days;d++){
    var el=document.createElement('div'); el.className='aw-cal-day';
    var dt=new Date(y,m,d); dt.setHours(0,0,0,0);
    if(dt<today||dt.getDay()===5){ el.classList.add('past'); el.textContent=d; }
    else{
      el.classList.add('avail'); el.textContent=d;
      if(awSelDate&&dt.toDateString()===awSelDate.toDateString()) el.classList.add('sel');
      if(dt.toDateString()===today.toDateString()) el.classList.add('today');
      el.onclick=(function(dd){return function(){awSelectDate(dd);};})(new Date(y,m,d));
    }
    g.appendChild(el);
  }
  awRenderSlots();
}
function awSelectDate(dt){ awSelDate=dt; awSelTime=null; awRenderCalendar(); awUpdateSelDT(); }
function awRenderSlots(){
  var c=document.getElementById('awTimeSlots'); c.innerHTML='';
  AW_TIMES.forEach(function(t,i){
    var el=document.createElement('div'); el.className='aw-slot';
    if(AW_UNAVAIL.indexOf(i)!==-1){ el.classList.add('unavail'); }
    else{ el.onclick=(function(tt){return function(){awSelTime=tt;awRenderSlots();awUpdateSelDT();};})(t); if(awSelTime===t) el.classList.add('sel'); }
    el.textContent=t; c.appendChild(el);
  });
}
function awUpdateSelDT(){
  var el=document.getElementById('awSelectedDT');
  if(awSelDate&&awSelTime){ el.className='aw-seldt show'; el.innerHTML='✅ Selected: <strong>'+awSelDate.toDateString()+'</strong> at <strong>'+awSelTime+'</strong>'; }
  else el.className='aw-seldt';
}
window.awChangeMonth=function(d){ awCalDate.setMonth(awCalDate.getMonth()+d); awRenderCalendar(); };
 
// ─── BOOKING SUBMIT ───
function awShowOverlay(msg){ document.getElementById('awOverlayText').textContent=msg; document.getElementById('awOverlay').classList.add('show'); }
function awHideOverlay(){ document.getElementById('awOverlay').classList.remove('show'); }
 
window.awSubmitBooking=async function(){
  var name=document.getElementById('awName').value.trim();
  var phone=document.getElementById('awPhone').value.trim();
  var svc=document.getElementById('awService').value;
  var area=document.getElementById('awArea').value;
  var errEl=document.getElementById('awBookError'); errEl.classList.remove('show');
  if(!name||!phone||!svc||!area||!awSelDate||!awSelTime){
    errEl.textContent='⚠️ Please fill in all required fields and select a date and time.';
    errEl.classList.add('show'); return;
  }
  var btn=document.getElementById('awBookBtn');
  btn.disabled=true; awShowOverlay('Sending your appointment request...');
  var payload={
    _subject:'[ADEEB Widget] New Appointment – '+svc+' – '+name,
    _replyto:CONTACT_EMAIL,
    name:name, phone:phone,
    email:document.getElementById('awEmail').value||'Not provided',
    service:svc, area:area,
    patient_age:document.getElementById('awAge').value||'Not specified',
    description:document.getElementById('awDesc').value||'No description',
    preferred_date:awSelDate.toDateString(),
    preferred_time:awSelTime,
    source:'Squarespace Embedded Widget – ADEEB_HEALTHAI'
  };
  try{
    var res=await fetch(FORMSPREE_BOOKING,{method:'POST',headers:{'Content-Type':'application/json','Accept':'application/json'},body:JSON.stringify(payload)});
    awHideOverlay();
    if(res.ok){
      document.getElementById('awBookSuccess').classList.add('show'); btn.disabled=false;
      ['awName','awPhone','awEmail','awAge','awDesc'].forEach(function(id){document.getElementById(id).value='';});
      document.getElementById('awService').value=''; document.getElementById('awArea').value='';
      awSelDate=null; awSelTime=null; awRenderCalendar(); awUpdateSelDT();
    } else {
      var d=await res.json();
      errEl.textContent='❌ '+((d&&d.errors&&d.errors[0]&&d.errors[0].message)||'Submission failed. Please WhatsApp us instead.');
      errEl.classList.add('show'); btn.disabled=false;
    }
  }catch(e){
    awHideOverlay();
    errEl.textContent='❌ Network error. Please WhatsApp us at +974 7105 9799 or email '+CONTACT_EMAIL+'.';
    errEl.classList.add('show'); btn.disabled=false;
  }
};
 
// ─── INIT ───
awAddMessage('ai', GREET.en);
awRenderCalendar();
})();
</script>
 
