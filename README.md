# Rekap-KIKC-FIT
Rekap kikc strava fit -pic
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<title>Rekap STRAVA KIKC FIT</title>
<style>
  body { font-family: Arial, sans-serif; margin: 20px; }
  h1 { text-align: center; }
  .header { margin-bottom:10px; }
  .row-blok { display:flex; align-items:flex-start; margin-bottom:20px; }
  .minggu-container { display:flex; gap:6px; flex:1; }
  .week { border:1px solid #000; width:230px; }
  .week-header { background:#ffc000; text-align:center; padding:4px; font-weight:bold; font-size:12px; }
  table { width:100%; border-collapse:collapse; }
  th, td { border:1px solid #000; padding:3px; text-align:center; font-size:11px; }
  tfoot td { font-weight:bold; background:#e2efda; }
  input[type="text"], input[type="number"] { width:98%; box-sizing:border-box; font-size:11px; }
  .box-user { border:1px solid #000; width:220px; background:#c6efce; text-align:center; }
  .box-user-header { background:#92d050; padding:4px; font-weight:bold; }
  .box-user input { width:90%; margin:6px 0; }
  .controls { display:flex; justify-content:space-between; margin-bottom:10px; }
  
  /* Saat print, hanya sembunyikan tombol, warna tetap dipakai */
  @media print {
    .no-print { display:none; }
  }

  .score-red  { background:#ff6666; }
  .score-green{ background:#92d050; }
</style>
</head>
<body>

<h1 style="margin-bottom:2px;">REKAP STRAVA KIKC FIT - PIC</h1>
<p style="text-align:center; font-size:10px; margin-top:1;">
  Aplikasi ini dibuat oleh wen's
</p>
<div class="header">
  Bulan:
  <input type="text" id="bulan" placeholder="Contoh: JANUARI">
</div>

<div class="controls no-print">
  <button onclick="tambahBlok()">Tambah Tabel + Pengguna</button>
  <button onclick="window.print()">Save PDF</button>
</div>

<div id="blokContainer"></div>

<script>
let jumlahBlok = 1;  // blok = 4 minggu + 1 pengguna

const mingguNama = ["MINGGU 1","MINGGU 2","MINGGU 3","MINGGU 4"];
const mingguRentangDefault = ["(tgl 1-9)","(tgl 10-16)","(tgl 17-23)","(tgl 24-30)"];

// render semua blok
function render() {
  const container = document.getElementById("blokContainer");
  container.innerHTML = "";

  for (let b = 0; b < jumlahBlok; b++) {
    const row = document.createElement("div");
    row.className = "row-blok";

    const mingguWrap = document.createElement("div");
    mingguWrap.className = "minggu-container";

    for (let m = 0; m < 4; m++) {
      const wIndex = b*4 + m;
      const weekDiv = document.createElement("div");
      weekDiv.className = "week";
      weekDiv.innerHTML = `
        <div class="week-header">
          ${mingguNama[m]}<br>
          <span id="rentang_${wIndex}">${mingguRentangDefault[m]}</span>
        </div>
        <table>
          <thead>
            <tr>
              <th>Tanggal</th>
              <th>Jarak (km)</th>
              <th>Kalori (Kcal)</th>
              <th>Point</th>
            </tr>
          </thead>
          <tbody id="tbody_${wIndex}">
            ${buatBarisAwal(wIndex)}
          </tbody>
          <tfoot>
            <tr>
              <td colspan="3">Total Score</td>
              <td id="cell_total_${wIndex}"><span id="total_${wIndex}">0</span></td>
            </tr>
            <tr>
              <td colspan="4" style="font-size:10px;font-style:italic;text-align:left;">
                CATATAN : LAPORAN INI DIBUAT DENGAN KESESUAIAN DATA
              </td>
            </tr>
          </tfoot>
        </table>
        <div class="no-print" style="text-align:center; margin-top:4px;">
          <button onclick="tambahBaris(${wIndex})">Tambah Baris</button>
        </div>
      `;
      mingguWrap.appendChild(weekDiv);
    }

    row.appendChild(mingguWrap);

    const userDiv = document.createElement("div");
    userDiv.className = "box-user";
    userDiv.innerHTML = `
      <div class="box-user-header">Pengguna</div>
      <input type="text" id="pengguna_${b}" placeholder="Nama pengguna">
    `;
    row.appendChild(userDiv);

    container.appendChild(row);
  }
}

// 4 baris awal per minggu
function buatBarisAwal(weekIndex) {
  let rows = "";
  for (let i = 0; i < 2; i++) {
    rows += buatSatuBaris(weekIndex, i);
  }
  return rows;
}

function buatSatuBaris(weekIndex, rowIndex) {
  return `
    <tr>
      <td><input type="text" data-week="${weekIndex}" data-row="${rowIndex}" class="tgl"></td>
      <td><input type="number" step="0.01" min="0"
                 data-week="${weekIndex}" data-row="${rowIndex}" class="jarak"></td>
      <td><input type="number" step="1" min="0"
                 data-week="${weekIndex}" data-row="${rowIndex}" class="kcal"></td>
      <td><span id="nilai_${weekIndex}_${rowIndex}">0</span></td>
    </tr>
  `;
}

// tambah baris dinamis
function tambahBaris(weekIndex) {
  const tbody = document.getElementById(`tbody_${weekIndex}`);
  const rowsNow = tbody.querySelectorAll("tr").length;
  const newIndex = rowsNow;
  const tr = document.createElement("tr");
  tr.innerHTML = `
    <td><input type="text" data-week="${weekIndex}" data-row="${newIndex}" class="tgl"></td>
    <td><input type="number" step="0.01" min="0"
               data-week="${weekIndex}" data-row="${newIndex}" class="jarak"></td>
    <td><input type="number" step="1" min="0"
               data-week="${weekIndex}" data-row="${newIndex}" class="kcal"></td>
    <td><span id="nilai_${weekIndex}_${newIndex}">0</span></td>
  `;
  tbody.appendChild(tr);
}

// tambah blok baru
function tambahBlok() {
  jumlahBlok++;
  render();
  hitung();
}

// hitung point & total
function hitung() {
  const totalMinggu = jumlahBlok * 4;
  for (let w = 0; w < totalMinggu; w++) {
    let total = 0;
    const tbody = document.getElementById(`tbody_${w}`);
    if (!tbody) continue;

    const rows = tbody.querySelectorAll("tr");
    rows.forEach((row, r) => {
      const jarakInput = row.querySelector(".jarak");
      const kcalInput  = row.querySelector(".kcal");
      const nilaiSpanId = `nilai_${w}_${r}`;
      let nilaiSpan = document.getElementById(nilaiSpanId);
      if (!nilaiSpan) {
        const lastCell = row.lastElementChild;
        if (lastCell && lastCell.querySelector("span")) {
          lastCell.querySelector("span").id = nilaiSpanId;
          nilaiSpan = document.getElementById(nilaiSpanId);
        }
      }
      if (!jarakInput || !kcalInput || !nilaiSpan) return;

      let nilai = 0;
      const jarak = parseFloat(jarakInput.value);
      const kcal  = parseFloat(kcalInput.value);

      if (!isNaN(jarak)) {
        if (jarak < 5) nilai = 2;
        else if (jarak => 5) nilai = 3;
      } else if (!isNaN(kcal)) {
        if (kcal <= 150) nilai = 2;
        else if (kcal => 151) nilai = 3;
      }

      nilaiSpan.textContent = nilai;
      total += nilai;
    });

    const totalSpan = document.getElementById(`total_${w}`);
    const totalCell = document.getElementById(`cell_total_${w}`);
    if (!totalSpan || !totalCell) continue;

    totalSpan.textContent = total;
    totalCell.classList.remove("score-red","score-green");
    if (total < 6) totalCell.classList.add("score-red");
    else if (total >= 6) totalCell.classList.add("score-green");
  }
}

// hitung otomatis saat input berubah
document.addEventListener("input", function(e){
  if (e.target.classList.contains("jarak") || e.target.classList.contains("kcal")) {
    hitung();
  }
});

// init
render();
</script>

</body>
</html>
