
<!doctype html>
<html lang="bn">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Smart Patient Triage </title>
  <style>
    :root{--bg:#f6f8fc;--card:#ffffff;--accent:#0b66ff;--muted:#6b7280;font-family:system-ui, -apple-system, 'Segoe UI', Roboto, 'Noto Sans Bengali', 'Noto Sans', Arial}
    body{background:var(--bg);margin:0;padding:28px;display:flex;justify-content:center}
    .container{width:100%;max-width:980px}
    header{display:flex;align-items:center;justify-content:space-between;margin-bottom:18px}
    h1{font-size:20px;margin:0}
    p.lead{margin:6px 0 0;color:var(--muted)}
    .card{background:var(--card);padding:18px;border-radius:12px;box-shadow:0 6px 18px rgba(15,23,42,0.06)}
    textarea{width:100%;min-height:110px;border-radius:8px;padding:12px;border:1px solid #000080;font-size:15px}
    .row{display:flex;gap:10px;margin-top:12px}
    button{background:var(--accent);color:#fff;border:0;padding:10px 14px;border-radius:8px;cursor:pointer;font-weight:600}
    button.secondary{background:#eef3ff;color:var(--accent);border:1px solid #d7e6ff}
    .results{margin-top:14px}
    .dept{padding:12px;border-radius:10px;border:1px solid #eef3ff;margin-bottom:10px}
    .tag{display:inline-block;background:#000080;padding:6px 8px;border-radius:999px;margin:6px 6px 0 0;font-size:13px}
    .doctor{font-size:14px;margin-top:6px}
    .meta{font-size:13px;color:var(--muted)}
    .flex{display:flex;gap:12px;align-items:center}
    .controls{display:flex;gap:8px;align-items:center}
    .theme-toggle{background:transparent;border:1px solid #e6eefb;padding:8px;border-radius:8px;cursor:pointer}
    .sample-tags{margin-top:12px}
    footer{margin-top:12px;font-size:13px;color:var(--muted)}
    @media(max-width:700px){.row{flex-direction:column}}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div>
        <h1>Smart Patient Triage </h1>
        <p class="lead">বাংলা/ইংরেজি ইনপুট)</p>
      </div>
      <div class="controls">
        <div class="meta">Provider: <strong id="Provider">Md.Jowel Rana </strong></div>
        <button class="theme-toggle" id="themeBtn">Toggle Theme</button>
      </div>
    </header>

    <div class="card">
      <label for="symptoms"><strong>লক্ষণ/সমস্যা লিখুন</strong></label>
      <textarea id="symptoms" placeholder="উদাহরণ: বুক ব্যথা, মাথা ঘোরা, চোখ লাল, জ্বর ১০৩"></textarea>

      <div class="row">
        <button id="triageBtn">কোন বিভাগের ডক্টর দেখাও</button>
        <button id="clearBtn" class="secondary">সাফ</button>
      </div>

      <div class="sample-tags" id="sampleTags"></div>

      <div class="results" id="results" aria-live="polite"></div>

      <footer>
        <div class="meta">Customize: ডাক্তারের তালিকা এবং সিরিয়ালের জন্যে নাম্বার   </div>
      </footer>
    </div>
  </div>

<script>
// ---------------------------
// Configuration (edit here)
// ---------------------------
const HOSPITAL_NAME = 'Sodesh Hospital,Mymensingh';

// Department -> representative keywords (both bn/en) and synonyms
const DEPT_MAP = {
  'Cardiology (হৃদরোগ)': ['বুক ব্যথা','chest pain','হৃদপিণ্ড','cardiac','palpitation','বুকে চাপ','heart'],
  'Pulmonology (ফুসফুস/শ্বাসপ্রশ্বাস)': ['কাশি','শ্বাসকষ্ট','shortness of breath','asthma','bronchitis'],
  'Gastroenterology (পেট/হজম)': ['বমি','পেট ব্যথা','diarrhea','গ্যাস্ট্রিক','acid reflux','উল্টা'],
  'Neurology (নিউরোলজি)': ['মাথা ঘোরা','মাথা ব্যথা','seizure','paralysis','stroke'],
  'Dermatology (চর্মরোগ)': ['চুলকানি','র‍্যাশ','চামড়া','skin','eczema'],
  'ENT (কান/নাক/গলা)': ['কান ব্যথা','গলা ব্যথা','nasal','sinus','hearing'],
  'Ophthalmology (চক্ষু)': ['চোখ লাল','চোখ ব্যথা','vision','eye'],
  'Orthopedics (অর্থোপেডিক্স)': ['হাড় ব্যথা','joint pain','back pain','fracture','sprain'],
  'General Physician': ['জ্বর','বমি','weakness','common cold','সাধারণ'],
};

// Doctors per department (demo)
const DOCTORS = {
  'Cardiology (হৃদরোগ)': [
    {name: 'ডা. আরিফ হাসান', qual: 'MBBS, FCPS (Cardiology)', phone: '+8801711-XXXXXX'},
    {name: 'ডা. সামিয়া রহমান', qual: 'MBBS, MD (Cardiology)', phone: '+8801711-YYYYYY'},
  ],
  'Pulmonology (ফুসফুস/শ্বাসপ্রশ্বাস)': [
    {name: 'ডা. রাকিবুল ইসলাম', qual: 'MBBS, MD (Respiratory)', phone: '+8801711-ZZZZZZ'}
  ],
  'Gastroenterology (পেট/হজম)': [
    {name: 'ডা. নাজিমা বেগম', qual: 'MBBS, FCPS (Medicine)', phone: '+8801711-AAAAAA'}
  ],
  'Neurology (নিউরোলজি)': [
    {name: 'ডা. মিলন কর', qual: 'MBBS, FCPS (Neurology)', phone: '+8801711-BBBBBB'}
  ],
  'Dermatology (চর্মরোগ)': [
    {name: 'ডা. নুসরাত ইসলাম', qual: 'MBBS, DDV', phone: '+8801711-CCCCCC'}
  ],
  'ENT (কান/নাক/গলা)': [
    {name: 'ডা. ফাহিমা খান', qual: 'MBBS, DLO', phone: '+8801711-DDDDDD'}
  ],
  'Ophthalmology (চক্ষু)': [
    {name: 'ডা. মিতু বোস', qual: 'MBBS, DO', phone: '+8801711-EEEEEE'}
  ],
  'Orthopedics (অর্থোপেডিক্স)': [
    {name: 'ডা.মোঃ নুরুল ইসলাম আকন্দ', qual: 'MBBS, MS (Ortho)', phone: '+8801711-FFFFFF'}
  ],
  'General Physician': [
    {name: 'ডা. খালেকুজ্জামান', qual: 'MBBS', phone: '+8801711-GGGGGG'}
  ],
};

// synonyms (map common colloquial -> formal keyword)
const SYNONYMS = {
  'বুকে চাপ': 'বুক ব্যথা',
  'বুক ধড়ফড়': 'palpitation',
  'উল্টা': 'বমি',
  'চুলকানি': 'র‍্যাশ',
  'চোখ লাল': 'চোখ লাল',
  'জ্বর': 'জ্বর'
};

// ---------------------------
// Utility functions
// ---------------------------
function normalize(text){
  return text.toLowerCase().replace(/[.,;!?:()"']/g,' ');
}

// simple Levenshtein distance
function levenshtein(a,b){
  if(a==null||b==null) return 999;
  a=a||'';b=b||'';
  const m=a.length,n=b.length; if(m===0) return n; if(n===0) return m;
  const dp = Array.from({length:m+1},()=>Array(n+1).fill(0));
  for(let i=0;i<=m;i++) dp[i][0]=i; for(let j=0;j<=n;j++) dp[0][j]=j;
  for(let i=1;i<=m;i++){
    for(let j=1;j<=n;j++){
      const cost = a[i-1]===b[j-1]?0:1;
      dp[i][j]=Math.min(dp[i-1][j]+1, dp[i][j-1]+1, dp[i-1][j-1]+cost);
    }
  }
  return dp[m][n];
}

// score match between symptom text and keyword (0..100)
function matchScore(symptomsText, keyword){
  const txt = normalize(symptomsText);
  const kw = normalize(keyword);
  if(txt.includes(kw)) return 100;
  const words = txt.split(/\s+/).filter(Boolean);
  // token overlap
  const kwParts = kw.split(/\s+/).filter(Boolean);
  let overlap = 0; for(const p of kwParts) if(words.includes(p)) overlap++;
  if(overlap>0) return Math.min(90, 50 + overlap*15);
  // fuzzy by levenshtein with each word
  for(const w of words){
    const d = levenshtein(w, kw);
    const maxLen = Math.max(w.length, kw.length);
    if(maxLen===0) continue;
    const sim = 1 - (d / maxLen); // 0..1
    if(sim>0.6) return Math.round(sim*80);
  }
  return 0;
}

// aggregate department scores
function triage(symptomsText){
  const suggestions = [];
  // expand synonyms
  let txt = symptomsText;
  for(const [k,v] of Object.entries(SYNONYMS)){
    const re = new RegExp(k,'gi');
    txt = txt.replace(re, v);
  }

  for(const [dept, keywords] of Object.entries(DEPT_MAP)){
    let score = 0;
    for(const kw of keywords){
      score = Math.max(score, matchScore(txt, kw));
    }
    // small boost if department exact word appears
    if(txt.toLowerCase().includes(dept.split(' ')[0].toLowerCase())) score = Math.max(score,60);
    if(score>0) suggestions.push({dept,score});
  }
  suggestions.sort((a,b)=>b.score-a.score);
  return suggestions;
}

// ---------------------------
// UI wiring
// ---------------------------
document.getElementById('hospitalName').innerText = HOSPITAL_NAME;
const symptomsEl = document.getElementById('symptoms');
const triageBtn = document.getElementById('triageBtn');
const clearBtn = document.getElementById('clearBtn');
const resultsEl = document.getElementById('results');
const sampleTagsEl = document.getElementById('sampleTags');

// sample tags
const sampleSymptoms = ['বুক ব্যথা','জ্বর ১০৩','চুলকানি ও র‍্যাশ','চোখ লাল','মাথা ঘোরা','কানের সমস্যা','দাঁত ব্যথা'];
sampleSymptoms.forEach(s=>{
  const b=document.createElement('button'); b.className='tag'; b.type='button'; b.innerText=s;
  b.onclick=()=>{ symptomsEl.value = symptomsEl.value ? symptomsEl.value + ' ' + s : s; symptomsEl.focus(); };
  sampleTagsEl.appendChild(b);
});

triageBtn.addEventListener('click', ()=>{
  const txt = symptomsEl.value.trim();
  if(!txt){ resultsEl.innerHTML = '<div class="dept">কোনও লক্ষণ দেওয়া হয়নি — কিছুমাত্র লিখে দেখুন।</div>'; return; }
  const out = triage(txt);
  if(out.length===0){ resultsEl.innerHTML = '<div class="dept">কোনও মিল পাওয়া যায়নি — নিকটস্থ General Physician দেখান অথবা লক্ষণ আরও বিস্তারিত লিখুন।</div>'; return; }

  let html = '<div class="dept"><strong>সম্ভাব্য বিভাগ (উপরে বেশি প্রাসঙ্গিক)</strong></div>';
  out.slice(0,6).forEach((item, idx)=>{
    const conf = Math.min(98, item.score);
    html += `<div class="dept"><strong>#${idx+1} ${item.dept}</strong> <div class="meta">অনুমান কনফিডেন্স: ${conf}%</div>`;
    // add doctors
    const docs = DOCTORS[item.dept] || [];
    if(docs.length){ html += '<div class="doctor">ডাক্তার: '; html += docs.map(d=>`<div><strong>${d.name}</strong> — ${d.qual} — <span class="meta">${d.phone}</span></div>`).join(''); html += '</div>'; }
    html += '</div>';
  });
  resultsEl.innerHTML = html;
});

clearBtn.addEventListener('click', ()=>{symptomsEl.value='';resultsEl.innerHTML=''; symptomsEl.focus();});

// theme toggle
let dark=false; document.getElementById('themeBtn').addEventListener('click', ()=>{
  dark = !dark; if(dark){ document.documentElement.style.setProperty('--bg','#0f1724'); document.documentElement.style.setProperty('--card','#071226'); document.documentElement.style.setProperty('--accent','#60a5fa'); document.documentElement.style.setProperty('--muted','#cbd5e1'); document.body.style.color='#e6eef8'; } else { document.documentElement.style.setProperty('--bg','#f6f8fc'); document.documentElement.style.setProperty('--card','#ffffff'); document.documentElement.style.setProperty('--accent','#0b66ff'); document.documentElement.style.setProperty('--muted','#6b7280'); document.body.style.color='#111827'; }});
</script>
</body>
</html>
