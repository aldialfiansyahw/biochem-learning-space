# biochem-learning-space
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>BIOCHEM | Learning Space</title>
<style>
:root {
  --navy:#12304a;
  --blue:#176b87;
  --cyan:#55b8c9;
  --bg:#f3f7fa;
  --text:#243746;
  --white:#ffffff;
}
*{box-sizing:border-box;scroll-behavior:smooth}
body{
  margin:0;font-family:Arial,sans-serif;
  background:var(--bg);color:var(--text);
  line-height:1.65;
}
header{
  background:var(--navy);color:white;
  padding:18px 7%;display:flex;
  align-items:center;justify-content:space-between;
  position:sticky;top:0;z-index:10;
}
.logo{font-size:20px;font-weight:bold;letter-spacing:1px}
nav{display:flex;gap:17px;flex-wrap:wrap}
nav a{color:white;text-decoration:none;font-size:13px}
nav a:hover{color:#7de0e8}
.hero{
  padding:75px 8%;color:white;
  background:linear-gradient(120deg,#12304a,#176b87);
}
.hero h1{font-size:48px;margin:5px 0}
.hero p{max-width:650px;color:#d9eaf0}
.btn{
  display:inline-block;background:var(--cyan);
  color:#102d43;padding:11px 20px;
  border-radius:7px;text-decoration:none;
  font-weight:bold;margin-top:15px;border:0;cursor:pointer;
}
.container{max-width:1150px;margin:auto;padding:35px 6%}
section{scroll-margin-top:85px}
.section-title{color:var(--navy);margin-bottom:5px}
.subtitle{color:#657987;margin-top:0}
.cards{
  display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:18px;margin-top:20px;
}
.card{
  background:white;padding:22px;border-radius:12px;
  box-shadow:0 3px 12px #15354a12;
  border:1px solid #e4edf1;
}
.card h3{color:var(--blue);margin-top:0}
.module{
  background:white;border-radius:10px;
  margin:12px 0;padding:18px;border-left:5px solid var(--cyan);
}
.module a{color:var(--blue);font-weight:bold}
.tag{color:#176b87;font-size:12px;font-weight:bold}
table{width:100%;border-collapse:collapse;background:white}
th,td{padding:12px;border:1px solid #dce6eb;text-align:left}
th{background:#e2f0f4;color:var(--navy)}
input,textarea,select{
  width:100%;padding:12px;margin:8px 0;
  border:1px solid #ccd9df;border-radius:7px;
}
button{
  background:var(--blue);color:white;
  padding:10px 17px;border:0;border-radius:7px;cursor:pointer;
}
footer{
  background:var(--navy);color:white;
  text-align:center;padding:25px;margin-top:40px;
}
.hidden{display:none}
@media(max-width:700px){
 header{align-items:flex-start;gap:12px;flex-direction:column}
 nav{gap:10px}
 .hero h1{font-size:35px}
}
</style>
</head>
<body>

<header>
  <div class="logo">⚛ BIOCHEM</div>
  <nav>
    <a href="#home">Home</a>
    <a href="#capaian">Capaian</a>
    <a href="#peta">Peta Materi</a>
    <a href="#modul">Modul</a>
    <a href="#glosarium">Glosarium</a>
    <a href="#sumber">Referensi</a>
    <a href="#lkpd">LKPD</a>
    <a href="#evaluasi">Evaluasi</a>
    <a href="#rubrik">Rubrik</a>
  </nav>
</header>

<!-- HOME -->
<section class="hero" id="home">
  <p>LEARNING MANAGEMENT SPACE</p>
  <h1>BIOCHEMISTRY</h1>
  <h2>Exploring the Chemistry of Life</h2>
  <p>
    Selamat datang di ruang pembelajaran Biokimia.
    Pelajari struktur, sifat, fungsi, dan metabolisme
    biomolekul yang mendasari berbagai proses kehidupan.
  </p>
  <a class="btn" href="#modul">MULAI BELAJAR →</a>
</section>

<!-- INTRODUCTION -->
<div class="container">
  <h2 class="section-title">Selamat Datang di BIOCHEM</h2>
  <p>
    Biokimia merupakan bidang ilmu yang mempelajari
    proses kimia dan molekuler dalam sistem kehidupan.
    Melalui LMS ini, mahasiswa akan mempelajari hubungan
    antara struktur biomolekul, fungsi biologis, reaksi
    enzimatis, dan proses metabolisme.
  </p>
  <div class="cards">
    <div class="card">
      <h3>🧬 Biomolecules</h3>
      <p>Memahami struktur dan fungsi karbohidrat, lipid,
      protein, dan asam nukleat.</p>
    </div>
    <div class="card">
      <h3>⚗ Enzymes</h3>
      <p>Memahami katalisis biologis dan regulasi aktivitas enzim.</p>
    </div>
    <div class="card">
      <h3>🔋 Metabolism</h3>
      <p>Menganalisis jalur metabolisme dan transformasi energi.</p>
    </div>
  </div>
</div>

<!-- CAPAIAN -->
<section class="container" id="capaian">
  <h2 class="section-title">Capaian Pembelajaran</h2>
  <p class="subtitle">Learning Outcomes</p>
  <div class="card">
    <h3>Capaian Pembelajaran Mata Kuliah (CPMK)</h3>
    <p>
      [Masukkan rumusan CPMK sesuai RPS mata kuliah Biokimia.]
    </p>
    <h3>Sub-CPMK</h3>
    <ol>
      <li>Menjelaskan konsep dasar Biokimia dan biomolekul.</li>
      <li>Menganalisis struktur dan fungsi karbohidrat, lipid,
      protein, serta asam nukleat.</li>
      <li>Menganalisis mekanisme kerja dan regulasi enzim.</li>
      <li>Menganalisis proses bioenergetika dan metabolisme.</li>
      <li>Menghubungkan proses metabolisme dengan fenomena biologis.</li>
    </ol>
    <p><b>Catatan:</b> Rumusan ini merupakan contoh awal dan perlu diselaraskan dengan RPS.</p>
  </div>
</section>

<!-- PETA MATERI -->
<section class="container" id="peta">
  <h2 class="section-title">Peta Konsep Biokimia</h2>
  <p class="subtitle">Concept Map</p>
  <div class="cards">
    <div class="card"><h3>Biomolekul</h3>
      <p>Karbohidrat • Lipid • Protein • Asam nukleat</p></div>
    <div class="card"><h3>Enzim</h3>
      <p>Struktur • Katalisis • Kinetika • Regulasi</p></div>
    <div class="card"><h3>Bioenergetika</h3>
      <p>ATP • Reaksi redoks • Transfer energi</p></div>
    <div class="card"><h3>Metabolisme</h3>
      <p>Katabolisme • Anabolisme • Integrasi metabolik</p></div>
  </div>
</section>

<!-- MODUL -->
<section class="container" id="modul">
  <h2 class="section-title">Modul Pembelajaran</h2>
  <p class="subtitle">Learning Modules</p>

  <div id="module-list"></div>
  <div class="card" id="module-content">
    <h3 id="module-title">Pilih modul pembelajaran</h3>
    <p id="module-description">
      Silakan pilih salah satu modul untuk mulai belajar.
    </p>
  </div>
</section>

<!-- GLOSARIUM -->
<section class="container" id="glosarium">
  <h2 class="section-title">Glosarium Biokimia</h2>
  <p class="subtitle">Key Terminologies</p>
  <div class="card">
    <input id="search-term" placeholder="Cari istilah Biokimia..."
    oninput="searchGlossary()">
    <div id="glossary-list"></div>
  </div>
</section>

<!-- SUMBER -->
<section class="container" id="sumber">
  <h2 class="section-title">Sumber Belajar</h2>
  <p class="subtitle">Learning Resources</p>
  <div class="cards">
    <div class="card">
      <h3>Buku Biokimia</h3>
      <p>Referensi utama untuk memahami konsep dan mekanisme Biokimia.</p>
      <a href="https://openstax.org/subjects/science"
      target="_blank">OpenStax Science →</a>
    </div>
    <div class="card">
      <h3>Protein Data Bank</h3>
      <p>Eksplorasi struktur tiga dimensi protein dan biomolekul.</p>
      <a href="https://www.rcsb.org/" target="_blank">RCSB PDB →</a>
    </div>
    <div class="card">
      <h3>PubMed</h3>
      <p>Penelusuran artikel penelitian biokimia.</p>
      <a href="https://pubmed.ncbi.nlm.nih.gov/"
      target="_blank">PubMed →</a>
    </div>
  </div>
</section>

<!-- LKPD -->
<section class="container" id="lkpd">
  <h2 class="section-title">LKPD dan Aktivitas Pembelajaran</h2>
  <p class="subtitle">Student Worksheet</p>
  <div class="card">
    <h3>Aktivitas Analisis Biokimia</h3>
    <p>
      Mahasiswa diminta menganalisis hubungan struktur
      biomolekul dengan fungsi biologis berdasarkan
      informasi dan data ilmiah.
    </p>
    <ol>
      <li>Identifikasi permasalahan.</li>
      <li>Kumpulkan informasi ilmiah.</li>
      <li>Analisis data dan mekanisme Biokimia.</li>
      <li>Susun kesimpulan berdasarkan bukti.</li>
      <li>Presentasikan hasil analisis.</li>
    </ol>
    <textarea id="worksheet" rows="5"
    placeholder="Tuliskan hasil analisis Anda di sini..."></textarea>
    <button onclick="downloadAnswer()">Unduh Jawaban LKPD</button>
  </div>
</section>

<!-- EVALUASI -->
<section class="container" id="evaluasi">
  <h2 class="section-title">Evaluasi Pembelajaran</h2>
  <p class="subtitle">Interactive Quiz</p>
  <div class="card">
    <div id="quiz"></div>
    <button onclick="checkQuiz()">Periksa Jawaban</button>
    <h3 id="result"></h3>
  </div>
</section>

<!-- RUBRIK -->
<section class="container" id="rubrik">
  <h2 class="section-title">Rubrik Penilaian</h2>
  <p class="subtitle">Assessment Rubric</p>
  <table>
    <tr><th>Aspek</th><th>Indikator</th><th>Skor Maksimal</th></tr>
    <tr><td>Penguasaan konsep</td><td>Ketepatan menjelaskan konsep Biokimia</td><td>4</td></tr>
    <tr><td>Analisis</td><td>Kemampuan menganalisis mekanisme</td><td>4</td></tr>
    <tr><td>Penggunaan bukti</td><td>Ketepatan menggunakan sumber ilmiah</td><td>4</td></tr>
    <tr><td>Komunikasi</td><td>Kejelasan penyajian hasil</td><td>4</td></tr>
  </table>
</section>

<footer>
  <h3>BIOCHEM | Learning Space</h3>
  <p>Digital Learning Environment for Biochemistry</p>
  <p>© 2026 Biochemistry Learning Space</p>
</footer>

<script>
const modules = [
 ["01","Pengantar Biokimia dan Biomolekul",
  "Konsep dasar Biokimia, unsur penyusun kehidupan, dan karakteristik biomolekul."],
 ["02","Air, pH, dan Sistem Buffer",
  "Sifat air, ikatan hidrogen, konsep pH, asam-basa, dan sistem penyangga."],
 ["03","Karbohidrat",
  "Struktur monosakarida, disakarida, polisakarida, dan fungsi biologis."],
 ["04","Lipid",
  "Asam lemak, trigliserida, fosfolipid, steroid, dan membran biologis."],
 ["05","Protein dan Asam Amino",
  "Struktur asam amino dan tingkat organisasi struktur protein."],
 ["06","Enzim dan Kinetika Enzim",
  "Mekanisme katalisis, faktor yang memengaruhi aktivitas, dan inhibisi enzim."],
 ["07","Asam Nukleat",
  "Struktur DNA, RNA, nukleotida, dan fungsi biologis."],
 ["08","Bioenergetika dan ATP",
  "Energi bebas, reaksi redoks, ATP, dan transfer energi."],
 ["09","Metabolisme Karbohidrat",
  "Glikolisis, glukoneogenesis, glikogenesis, dan glikogenolisis."],
 ["10","Metabolisme Lipid",
  "Beta-oksidasi, sintesis asam lemak, dan metabolisme lipid."],
 ["11","Metabolisme Protein",
  "Transaminasi, deaminasi, dan siklus urea."],
 ["12","Integrasi Metabolisme",
  "Hubungan metabolisme karbohidrat, lipid, dan protein."]
];

const moduleList = document.getElementById("module-list");
modules.forEach((m,i)=>{
 const item=document.createElement("div");
 item.className="module";
 const title=document.createElement("h3");
 title.textContent="Modul "+m[0]+" | "+m[1];
 const desc=document.createElement("p");
 desc.textContent=m[2];
 const btn=document.createElement("button");
 btn.textContent="Pelajari Modul →";
 btn.onclick=()=>showModule(i);
 item.append(title,desc,btn);
 moduleList.appendChild(item);
});

function showModule(i){
 document.getElementById("module-title").textContent=modules[i][1];
 document.getElementById("module-description").textContent=
 modules[i][2] + " Materi lengkap, ilustrasi, video, dan aktivitas pembelajaran dapat ditambahkan pada modul ini.";
 document.getElementById("module-content").scrollIntoView();
}

const terms=[
 ["ATP","Molekul pembawa energi utama dalam sel."],
 ["Enzim","Biokatalis yang mempercepat reaksi kimia."],
 ["Glikolisis","Proses pemecahan glukosa menjadi piruvat."],
 ["Lipid","Kelompok biomolekul yang umumnya bersifat hidrofobik."],
 ["Protein","Polimer asam amino yang memiliki fungsi biologis."],
 ["pH","Ukuran aktivitas ion hidrogen dalam larutan."],
 ["Metabolisme","Keseluruhan reaksi kimia dalam organisme."]
];

function searchGlossary(){
 const q=document.getElementById("search-term").value.toLowerCase();
 const result=terms.filter(t=>t[0].toLowerCase().includes(q)||
 t[1].toLowerCase().includes(q));
 document.getElementById("glossary-list").innerHTML=
 result.map(t=>"<p><b>"+t[0]+"</b>: "+t[1]+"</p>").join("");
}
searchGlossary();

const questions=[
 {q:"Molekul yang berfungsi sebagai sumber energi langsung bagi berbagai proses sel adalah...",
  a:["DNA","ATP","Kolesterol","Selulosa"],correct:1},
 {q:"Unit penyusun utama protein adalah...",
  a:["Asam lemak","Monosakarida","Asam amino","Nukleotida"],correct:2},
 {q:"Enzim mempercepat reaksi dengan cara...",
  a:["Meningkatkan energi aktivasi","Menurunkan energi aktivasi",
  "Mengubah kesetimbangan reaksi","Menghabiskan substrat"],correct:1}
];

const quiz=document.getElementById("quiz");
questions.forEach((q,i)=>{
 const div=document.createElement("div");
 div.innerHTML="<b>"+(i+1)+". "+q.q+"</b>";
 q.a.forEach((a,j)=>{
  const label=document.createElement("label");
  label.style.display="block";
  const input=document.createElement("input");
  input.type="radio";input.name="q"+i;input.value=j;
  input.style.width="auto";
  label.append(input,document.createTextNode(" "+a));
  div.appendChild(label);
 });
 quiz.appendChild(div);
});

function checkQuiz(){
 let score=0;
 questions.forEach((q,i)=>{
 const selected=document.querySelector('input[name="q'+i+'"]:checked');
 if(selected&&Number(selected.value)===q.correct)score++;
 });
 document.getElementById("result").textContent=
 "Nilai Anda: "+score+"/"+questions.length+
 " ("+Math.round(score/questions.length*100)+")";
}

function downloadAnswer(){
 const answer=document.getElementById("worksheet").value;
 if(!answer.trim()){alert("Silakan isi jawaban terlebih dahulu.");return;}
 const blob=new Blob([answer],{type:"text/plain;charset=utf-8"});
 const url=URL.createObjectURL(blob);
 const a=document.createElement("a");
 a.href=url;a.download="Jawaban-LKPD-Biokimia.txt";
 a.click();URL.revokeObjectURL(url);
}
</script>
</body>
</html>
