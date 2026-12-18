<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Gudang Bahan Baku, Pengambilan & Nota Tagihan</title>
  <style>
    :root {
      --bg-start: #fff0f6;
      --bg-end: #ffd6e7;
      --card-bg: #ffffff;
      --primary: #d63384;
      --primary-hover: #b8256f;
      --accent: #fce4ec;
      --accent-soft: #fff6fa;
      --text-main: #3d1c2e;
      --text-muted: #7a4b63;
      --border: #f5c2d7;
    }

    * { box-sizing: border-box; font-family: 'Segoe UI', system-ui, sans-serif; }

    body {
      margin: 0;
      padding: 20px;
      min-height: 100vh;
      background: linear-gradient(135deg, var(--bg-start), var(--bg-end));
      color: var(--text-main);
    }

    .container { max-width: 1040px; margin: 0 auto; }

    h1 { text-align: center; color: var(--primary); margin-bottom: 6px; font-size: 1.8rem; }
    h2 {
      margin: 0 0 14px 0;
      font-size: 1.18rem;
      color: var(--primary);
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
    }

    .subtitle { text-align: center; color: var(--text-muted); margin-bottom: 10px; font-size: 0.95rem; }
    .sync-status { text-align: center; margin-bottom: 20px; }
    .sync-badge {
      display: inline-block;
      padding: 5px 12px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 600;
      background: #ffe3f0;
      color: var(--primary);
      border: 1px solid var(--border);
    }

    .card {
      background: var(--card-bg);
      border-radius: 16px;
      padding: 20px;
      box-shadow: 0 8px 24px rgba(214, 51, 132, 0.12);
      border: 1px solid var(--border);
      margin-bottom: 20px;
    }

    .form-grid {
      display: grid;
      grid-template-columns: 2fr 1.1fr 1fr 1fr;
      gap: 12px;
      align-items: end;
    }

    .pickup-grid {
      display: grid;
      grid-template-columns: 1.6fr 1.6fr 1fr 1fr auto;
      gap: 10px;
      align-items: end;
      background: var(--accent-soft);
      padding: 12px;
      border-radius: 12px;
      border: 1px dashed var(--border);
      margin-bottom: 14px;
    }

    .report-toolbar {
      display: grid;
      grid-template-columns: 1fr 1.4fr auto;
      gap: 10px;
      align-items: end;
      margin-bottom: 14px;
    }

    @media (max-width: 820px) {
      .form-grid, .pickup-grid, .report-toolbar { grid-template-columns: 1fr; }
    }

    label { display: block; font-size: 0.84rem; font-weight: 600; margin-bottom: 4px; color: var(--text-muted); }

    input, select {
      width: 100%;
      padding: 10px 12px;
      border: 1.5px solid var(--border);
      border-radius: 10px;
      font-size: 0.94rem;
      outline: none;
      background: #fff9fb;
      color: var(--text-main);
    }

    input:focus, select:focus { border-color: var(--primary); background: #fff; }

    .btn {
      padding: 10px 15px;
      border: none;
      border-radius: 10px;
      font-weight: 600;
      cursor: pointer;
      transition: 0.2s;
      font-size: 0.9rem;
    }

    .btn-row { display: flex; gap: 10px; margin-top: 12px; flex-wrap: wrap; }
    .btn-primary { background: var(--primary); color: #fff; flex: 1; min-width: 200px; }
    .btn-primary:hover { background: var(--primary-hover); }
    .btn-secondary { background: var(--primary); color: #fff; white-space: nowrap; }
    .btn-secondary:hover { background: var(--primary-hover); }
    .btn-outline { background: #fff0f6; color: var(--primary); border: 1px solid var(--border); }
    .btn-outline:hover { background: #ffe3f0; }
    .btn-sm { padding: 5px 8px; font-size: 0.78rem; border-radius: 8px; }
    .btn-edit { background: #ffe3f0; color: var(--primary); }
    .btn-quick { background: #fce4ec; color: #9d174d; border: 1px solid var(--border); }
    .btn-quick:hover { background: #f8bbd0; }
    .btn-delete { background: #ffebe9; color: #c92a2a; }

    .preview-box {
      margin-top: 12px;
      padding: 10px 14px;
      background: var(--accent);
      border-radius: 10px;
      font-size: 0.9rem;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
    }

    .preview-price { font-weight: 700; color: var(--primary); font-size: 1.05rem; }

    table { width: 100%; border-collapse: collapse; font-size: 0.88rem; }
    th, td { padding: 10px 8px; text-align: left; border-bottom: 1px solid var(--border); vertical-align: middle; }
    th { background: var(--accent); color: var(--primary); font-weight: 700; }
    tr:last-child td { border-bottom: none; }

    .badge {
      background: #fff0f6;
      color: var(--primary);
      padding: 3px 8px;
      border-radius: 20px;
      font-weight: 600;
      font-size: 0.8rem;
      border: 1px solid var(--border);
      display: inline-block;
    }

    .actions { display: flex; gap: 5px; flex-wrap: wrap; }
    .empty-state { text-align: center; color: var(--text-muted); padding: 18px; }

    .summary-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));
      gap: 12px;
      margin: 12px 0 16px;
    }
    .summary-box {
      background: var(--accent);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px 14px;
    }
    .summary-box.highlight { background: #ffe3f0; border-color: var(--primary); }
    .summary-label { font-size: 0.8rem; color: var(--text-muted); font-weight: 600; }
    .summary-val { font-size: 1.15rem; font-weight: 800; color: var(--primary); margin-top: 2px; }

    /* Modal / Area Cetak Nota Tagihan */
    .invoice-modal {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(61, 28, 46, 0.55);
      z-index: 999;
      padding: 20px;
      overflow-y: auto;
    }
    .invoice-modal.open { display: flex; justify-content: center; align-items: flex-start; }
    .invoice-paper {
      width: 100%;
      max-width: 720px;
      background: #fff;
      color: #222;
      border-radius: 12px;
      padding: 28px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.25);
    }
    .invoice-kop {
      border-bottom: 2px solid #d63384;
      padding-bottom: 10px;
      margin-bottom: 14px;
    }
    .invoice-header {
      display: flex;
      justify-content: space-between;
      border-bottom: 1px solid #f5c2d7;
      padding-bottom: 12px;
      margin-bottom: 16px;
      gap: 12px;
      flex-wrap: wrap;
    }
    .invoice-actions { display: flex; gap: 10px; justify-content: flex-end; margin-top: 18px; flex-wrap: wrap; }

    @media print {
      body { background: #fff !important; padding: 0 !important; }
      .container, .no-print { display: none !important; }
      .invoice-modal { display: block !important; position: static !important; background: none !important; padding: 0 !important; }
      .invoice-paper { box-shadow: none !important; max-width: 100% !important; padding: 0 !important; }
      .invoice-actions { display: none !important; }
    }
  </style>
</head>
<body>

<div class="container">
  <h1>Gudang Bahan Baku & Nota Tagihan</h1>
  <p class="subtitle">Auto-save • Firebase Real-Time • Pengambilan 1-klik • Kop perusahaan & auto-print</p>
  <div class="sync-status">
    <span class="sync-badge" id="syncBadge">Menghubungkan ke Firebase...</span>
  </div>

  <!-- 1. INPUT / AUTO-SAVE BAHAN BAKU -->
  <div class="card">
    <h2 id="formHeading">Input / Update Stok Bahan Baku</h2>
    <form id="itemForm">
      <input type="hidden" id="editId" value="">
      <div class="form-grid">
        <div>
          <label for="name">Nama Bahan</label>
          <input type="text" id="name" placeholder="Contoh: Daging Sapi / Kopi Arabika" required>
        </div>
        <div>
          <label for="price">Harga Beli Kemasan (Rp)</label>
          <input type="number" id="price" placeholder="120000" min="0" required>
        </div>
        <div>
          <label for="qty">Stok Saat Ini</label>
          <input type="number" id="qty" step="any" placeholder="1" min="0" required>
        </div>
        <div>
          <label for="unit">Satuan</label>
          <select id="unit">
            <option value="kg">Kilogram (kg)</option>
            <option value="gram">Gram (g)</option>
            <option value="liter">Liter (L)</option>
            <option value="ml">Mililiter (ml)</option>
            <option value="pcs">Pcs / Buah</option>
          </select>
        </div>
      </div>

      <div class="preview-box">
        <span>Estimasi harga per satuan terkecil (HPP):</span>
        <span class="preview-price" id="livePreview">Rp 0 / gram</span>
      </div>

      <div class="btn-row">
        <button type="submit" class="btn btn-primary" id="submitBtn">Simpan ke Gudang</button>
        <button type="button" class="btn btn-outline" id="cancelEditBtn" style="display:none;">Selesai Edit / Tambah Baru</button>
      </div>
    </form>
  </div>

  <!-- 2. DAFTAR STOK & PENGAMBILAN 1-KLIK -->
  <div class="card">
    <h2>
      <span>Daftar Stok Gudang & Pengambilan Cepat</span>
      <input type="text" id="quickCompanyDefault" placeholder="Nama perusahaan untuk 1-klik (opsional)" style="max-width:290px;">
    </h2>
    <div style="margin-bottom:12px;">
      <input type="text" id="searchInput" placeholder="Cari bahan baku...">
    </div>
    <div style="overflow-x:auto;">
      <table>
        <thead>
          <tr>
            <th>Nama Bahan</th>
            <th>Harga Beli</th>
            <th>Stok Akhir</th>
            <th>Harga / Satuan Kecil</th>
            <th>Ambil 1-Klik</th>
            <th>Aksi</th>
          </tr>
        </thead>
        <tbody id="tableBody"></tbody>
      </table>
    </div>
  </div>

  <!-- 3. INPUT PENGAMBILAN PER PERUSAHAAN -->
  <div class="card">
    <h2>Catat Pengambilan Bahan (Update Stok Akhir Otomatis)</h2>
    <div class="pickup-grid">
      <div>
        <label for="pickupCompany">Perusahaan Pengambil</label>
        <input type="text" id="pickupCompany" list="companySuggestions" placeholder="Contoh: PT Maju Jaya">
        <datalist id="companySuggestions"></datalist>
      </div>
      <div>
        <label for="pickupItemSelect">Bahan Baku</label>
        <select id="pickupItemSelect"></select>
      </div>
      <div>
        <label for="pickupQty">Jumlah Diambil</label>
        <input type="number" id="pickupQty" step="any" min="0.001" placeholder="250">
      </div>
      <div>
        <label for="pickupUnit">Satuan</label>
        <select id="pickupUnit">
          <option value="gram">Gram (g)</option>
          <option value="kg">Kilogram (kg)</option>
          <option value="ml">Mililiter (ml)</option>
          <option value="liter">Liter (L)</option>
          <option value="pcs">Pcs / Buah</option>
        </select>
      </div>
      <div>
        <button type="button" class="btn btn-secondary" id="recordPickupBtn">Catat & Kurangi</button>
      </div>
    </div>

    <div style="overflow-x:auto;">
      <table>
        <thead>
          <tr>
            <th>Tanggal</th>
            <th>Perusahaan</th>
            <th>Bahan</th>
            <th>Jumlah</th>
            <th>Nilai Tagihan</th>
            <th>Stok Akhir Saat Itu</th>
            <th>Aksi</th>
          </tr>
        </thead>
        <tbody id="pickupTableBody"></tbody>
      </table>
    </div>
  </div>

  <!-- 4. REKAP AKHIR BULAN & CETAK NOTA TAGIHAN -->
  <div class="card">
    <h2>Rekap Akhir Bulan & Nota Tagihan Perusahaan</h2>

    <div class="form-grid" style="margin-bottom:12px;">
      <div>
        <label for="senderName">Nama Perusahaan Pengirim (Kop)</label>
        <input type="text" id="senderName" placeholder="Contoh: CRUZ SUPPLY & GUDANG">
      </div>
      <div>
        <label for="senderAddress">Alamat / Kota</label>
        <input type="text" id="senderAddress" placeholder="Contoh: Jl. Merdeka No. 10, Blitar">
      </div>
      <div>
        <label for="senderContact">Kontak / Telepon</label>
        <input type="text" id="senderContact" placeholder="Contoh: 0812-3456-7890">
      </div>
      <div>
        <label for="autoPrintToggle">Mode Cetak</label>
        <select id="autoPrintToggle">
          <option value="on" selected>Otomatis buka dialog print</option>
          <option value="off">Preview saja (manual print)</option>
        </select>
      </div>
    </div>

    <div class="report-toolbar">
      <div>
        <label for="reportMonth">Periode Bulan</label>
        <input type="month" id="reportMonth">
      </div>
      <div>
        <label for="reportCompany">Pilih Perusahaan Pengambil</label>
        <select id="reportCompany">
          <option value="">-- Semua Perusahaan --</option>
        </select>
      </div>
      <div>
        <button type="button" class="btn btn-secondary" id="openInvoiceBtn">Cetak Nota Tagihan</button>
      </div>
    </div>

    <div class="summary-grid">
      <div class="summary-box">
        <div class="summary-label">Total Transaksi Pengambilan</div>
        <div class="summary-val" id="sumTxCount">0</div>
      </div>
      <div class="summary-box">
        <div class="summary-label">Total Berat / Volume Diambil</div>
        <div class="summary-val" id="sumWeight">0 g/ml</div>
      </div>
      <div class="summary-box highlight">
        <div class="summary-label">Total Tagihan Akhir Bulan</div>
        <div class="summary-val" id="sumTotalBill">Rp 0</div>
      </div>
    </div>

    <div style="overflow-x:auto;">
      <table>
        <thead>
          <tr>
            <th>Perusahaan</th>
            <th>Bahan</th>
            <th>Total Diambil</th>
            <th>Stok Akhir Gudang</th>
            <th>Subtotal Tagihan</th>
          </tr>
        </thead>
        <tbody id="monthlyReportBody"></tbody>
      </table>
    </div>
  </div>
</div>

<!-- MODAL NOTA TAGIHAN -->
<div class="invoice-modal" id="invoiceModal">
  <div class="invoice-paper">
    <div class="invoice-kop" id="invKop">
      <div id="invSenderName" style="font-size:1.25rem;font-weight:800;color:#d63384;letter-spacing:0.4px;">NAMA PERUSAHAAN PENGIRIM</div>
      <div id="invSenderMeta" style="font-size:0.86rem;color:#555;margin-top:2px;">Alamat • Kontak</div>
    </div>

    <div class="invoice-header">
      <div>
        <h2 style="margin:0;color:#d63384;">NOTA TAGIHAN PENGAMBILAN BAHAN</h2>
        <div id="invPeriod" style="font-size:0.9rem;color:#555;">Periode: -</div>
      </div>
      <div style="text-align:right;font-size:0.9rem;">
        <div><strong>Kepada:</strong> <span id="invCompany">-</span></div>
        <div><strong>Tanggal Cetak:</strong> <span id="invDate">-</span></div>
      </div>
    </div>

    <table>
      <thead>
        <tr>
          <th>Bahan</th>
          <th>Total Diambil</th>
          <th>Harga / Satuan Kecil</th>
          <th>Stok Akhir Gudang</th>
          <th>Tagihan</th>
        </tr>
      </thead>
      <tbody id="invBody"></tbody>
    </table>

    <div style="margin-top:16px;text-align:right;font-size:1.15rem;font-weight:800;color:#d63384;">
      Total Tagihan: <span id="invGrandTotal">Rp 0</span>
    </div>

    <div class="invoice-actions">
      <button type="button" class="btn btn-outline" id="closeInvoiceBtn">Tutup</button>
      <button type="button" class="btn btn-secondary" onclick="window.print()">Print / Simpan PDF</button>
    </div>
  </div>
</div>

<script type="module">
  import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
  import {
    getDatabase, ref, push, update, remove, onValue
  } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-database.js";

  // GANTI dengan konfigurasi Firebase Realtime Database Anda
  const firebaseConfig = {
    apiKey: "ISI_API_KEY_ANDA",
    authDomain: "ISI_PROJECT_ID.firebaseapp.com",
    databaseURL: "https://ISI_PROJECT_ID-default-rtdb.asia-southeast1.firebasedatabase.app",
    projectId: "ISI_PROJECT_ID",
    storageBucket: "ISI_PROJECT_ID.appspot.com",
    messagingSenderId: "ISI_SENDER_ID",
    appId: "ISI_APP_ID"
  };

  const app = initializeApp(firebaseConfig);
  const db = getDatabase(app);
  const itemsRef = ref(db, "gudang_bahan_baku");
  const pickupsRef = ref(db, "pengambilan_bahan");

  // Elemen
  const form = document.getElementById('itemForm');
  const formHeading = document.getElementById('formHeading');
  const nameInput = document.getElementById('name');
  const priceInput = document.getElementById('price');
  const qtyInput = document.getElementById('qty');
  const unitSelect = document.getElementById('unit');
  const editIdInput = document.getElementById('editId');
  const livePreview = document.getElementById('livePreview');
  const submitBtn = document.getElementById('submitBtn');
  const cancelEditBtn = document.getElementById('cancelEditBtn');
  const tableBody = document.getElementById('tableBody');
  const searchInput = document.getElementById('searchInput');
  const quickCompanyDefault = document.getElementById('quickCompanyDefault');
  const syncBadge = document.getElementById('syncBadge');

  const pickupCompany = document.getElementById('pickupCompany');
  const companySuggestions = document.getElementById('companySuggestions');
  const pickupItemSelect = document.getElementById('pickupItemSelect');
  const pickupQty = document.getElementById('pickupQty');
  const pickupUnit = document.getElementById('pickupUnit');
  const recordPickupBtn = document.getElementById('recordPickupBtn');
  const pickupTableBody = document.getElementById('pickupTableBody');

  const senderNameInput = document.getElementById('senderName');
  const senderAddressInput = document.getElementById('senderAddress');
  const senderContactInput = document.getElementById('senderContact');
  const autoPrintToggle = document.getElementById('autoPrintToggle');

  const reportMonth = document.getElementById('reportMonth');
  const reportCompany = document.getElementById('reportCompany');
  const monthlyReportBody = document.getElementById('monthlyReportBody');
  const sumTxCount = document.getElementById('sumTxCount');
  const sumWeight = document.getElementById('sumWeight');
  const sumTotalBill = document.getElementById('sumTotalBill');

  const invoiceModal = document.getElementById('invoiceModal');
  const openInvoiceBtn = document.getElementById('openInvoiceBtn');
  const closeInvoiceBtn = document.getElementById('closeInvoiceBtn');

  let itemsList = [];
  let pickupsList = [];
  let autoSaveTimer = null;

  const nowInit = new Date();
  reportMonth.value = `${nowInit.getFullYear()}-${String(nowInit.getMonth() + 1).padStart(2, '0')}`;

  // Muat identitas kop tersimpan
  const savedKop = JSON.parse(localStorage.getItem('kop_perusahaan_pengirim') || '{}');
  if (savedKop.name) senderNameInput.value = savedKop.name;
  if (savedKop.address) senderAddressInput.value = savedKop.address;
  if (savedKop.contact) senderContactInput.value = savedKop.contact;

  function saveKopConfig() {
    localStorage.setItem('kop_perusahaan_pengirim', JSON.stringify({
      name: senderNameInput.value.trim(),
      address: senderAddressInput.value.trim(),
      contact: senderContactInput.value.trim()
    }));
  }
  [senderNameInput, senderAddressInput, senderContactInput].forEach(el => {
    el.addEventListener('input', saveKopConfig);
  });

  function toSmall(qty, unit) {
    const q = Number(qty) || 0;
    if (unit === 'kg') return { amount: q * 1000, smallUnit: 'gram' };
    if (unit === 'liter') return { amount: q * 1000, smallUnit: 'ml' };
    if (unit === 'gram') return { amount: q, smallUnit: 'gram' };
    if (unit === 'ml') return { amount: q, smallUnit: 'ml' };
    return { amount: q, smallUnit: 'pcs' };
  }

  function fromSmallToPackageUnit(smallAmount, packageUnit) {
    if (packageUnit === 'kg' || packageUnit === 'liter') return smallAmount / 1000;
    return smallAmount;
  }

  function calcUnitPrice(price, qty, unit) {
    if (!price || !qty || qty <= 0) return { value: 0, label: 'gram' };
    const s = toSmall(qty, unit);
    return { value: price / s.amount, label: s.smallUnit };
  }

  function formatRp(n) {
    return 'Rp ' + (Number(n) || 0).toLocaleString('id-ID', { minimumFractionDigits: 0, maximumFractionDigits: 2 });
  }

  function nowMeta() {
    const d = new Date();
    const monthKey = `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}`;
    const timeStr = d.toLocaleDateString('id-ID') + ' ' + d.toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' });
    return { monthKey, timeStr, timestamp: Date.now() };
  }

  function updatePreview() {
    const c = calcUnitPrice(Number(priceInput.value), Number(qtyInput.value), unitSelect.value);
    livePreview.textContent = `${formatRp(c.value)} / ${c.label}`;
  }

  function setEditMode(item) {
    editIdInput.value = item.id;
    nameInput.value = item.name;
    priceInput.value = item.price;
    qtyInput.value = item.qty;
    unitSelect.value = item.unit;
    formHeading.textContent = `Edit Bahan Baku (Auto-Save Aktif: ${item.name})`;
    submitBtn.textContent = 'Simpan Salinan Baru';
    cancelEditBtn.style.display = 'inline-block';
    updatePreview();
  }

  function exitEditMode(clear = true) {
    clearTimeout(autoSaveTimer);
    editIdInput.value = '';
    formHeading.textContent = 'Input / Update Stok Bahan Baku';
    submitBtn.textContent = 'Simpan ke Gudang';
    cancelEditBtn.style.display = 'none';
    if (clear) { form.reset(); updatePreview(); }
  }

  cancelEditBtn.addEventListener('click', () => exitEditMode(true));

  async function autoSaveEdit() {
    const id = editIdInput.value;
    if (!id) return;
    const name = nameInput.value.trim();
    const price = Number(priceInput.value);
    const qty = Number(qtyInput.value);
    const unit = unitSelect.value;
    if (!name || price < 0 || qty < 0) return;

    const { timeStr } = nowMeta();
    syncBadge.textContent = 'Menyimpan perubahan otomatis...';
    try {
      await update(ref(db, `gudang_bahan_baku/${id}`), { name, price, qty, unit, updatedAt: timeStr });
      syncBadge.textContent = `Terhubung • Auto-save ${timeStr}`;
    } catch (e) {
      syncBadge.textContent = 'Gagal auto-save';
    }
  }

  [nameInput, priceInput, qtyInput, unitSelect].forEach(el => {
    el.addEventListener('input', () => {
      updatePreview();
      if (editIdInput.value) {
        clearTimeout(autoSaveTimer);
        autoSaveTimer = setTimeout(autoSaveEdit, 450);
      }
    });
    el.addEventListener('change', () => {
      updatePreview();
      if (editIdInput.value) { clearTimeout(autoSaveTimer); autoSaveEdit(); }
    });
  });

  function renderItems() {
    const kw = searchInput.value.toLowerCase();
    const filtered = itemsList.filter(i => i.name.toLowerCase().includes(kw));

    pickupItemSelect.innerHTML = itemsList.map(i =>
      `<option value="${i.id}">${i.name} (Sisa: ${i.qty} ${i.unit})</option>`
    ).join('');

    if (!filtered.length) {
      tableBody.innerHTML = `<tr><td colspan="6" class="empty-state">Belum ada bahan baku.</td></tr>`;
      return;
    }

    tableBody.innerHTML = filtered.map(item => {
      const c = calcUnitPrice(item.price, item.qty, item.unit);
      const isMass = item.unit === 'kg' || item.unit === 'gram';
      const isVol = item.unit === 'liter' || item.unit === 'ml';
      const quickBtns = isMass
        ? `<button class="btn btn-sm btn-quick" onclick="window.quickPickup('${item.id}', 100, 'gram')">-100g</button>
           <button class="btn btn-sm btn-quick" onclick="window.quickPickup('${item.id}', 1, 'kg')">-1kg</button>`
        : isVol
          ? `<button class="btn btn-sm btn-quick" onclick="window.quickPickup('${item.id}', 250, 'ml')">-250ml</button>
             <button class="btn btn-sm btn-quick" onclick="window.quickPickup('${item.id}', 1, 'liter')">-1L</button>`
          : `<button class="btn btn-sm btn-quick" onclick="window.quickPickup('${item.id}', 1, 'pcs')">-1pcs</button>`;

      return `
        <tr>
          <td><strong>${item.name}</strong></td>
          <td>${formatRp(item.price)}</td>
          <td><span class="badge">${Number(item.qty).toLocaleString('id-ID')} ${item.unit}</span></td>
          <td>${formatRp(c.value)} / ${c.label}</td>
          <td class="actions">${quickBtns}</td>
          <td class="actions">
            <button class="btn btn-sm btn-edit" onclick="window.editItem('${item.id}')">Edit</button>
            <button class="btn btn-sm btn-delete" onclick="window.deleteItem('${item.id}')">Hapus</button>
          </td>
        </tr>
      `;
    }).join('');
  }

  async function processPickup(itemId, rawQty, rawUnit, companyName) {
    const item = itemsList.find(i => i.id === itemId);
    if (!item) return alert('Bahan tidak ditemukan.');
    const company = (companyName || '').trim() || 'Umum / Internal';

    const itemSmall = toSmall(item.qty, item.unit);
    const takeSmall = toSmall(rawQty, rawUnit);

    if (takeSmall.amount <= 0) return alert('Jumlah pengambilan harus lebih dari 0.');
    if (takeSmall.amount > itemSmall.amount) {
      return alert(`Stok tidak cukup! Sisa ${item.name}: ${item.qty} ${item.unit}.`);
    }

    const remainingSmall = itemSmall.amount - takeSmall.amount;
    const newPackageQty = Number(fromSmallToPackageUnit(remainingSmall, item.unit).toFixed(4));
    const unitPrice = calcUnitPrice(item.price, item.qty, item.unit).value;
    const billAmount = takeSmall.amount * unitPrice;
    const meta = nowMeta();

    await update(ref(db, `gudang_bahan_baku/${item.id}`), {
      qty: newPackageQty,
      updatedAt: meta.timeStr
    });

    await push(pickupsRef, {
      company,
      itemId: item.id,
      itemName: item.name,
      unit: item.unit,
      takeQty: Number(rawQty),
      takeUnit: rawUnit,
      takeSmallAmount: takeSmall.amount,
      smallUnit: takeSmall.smallUnit,
      unitPrice,
      billAmount,
      remainingStockLabel: `${newPackageQty} ${item.unit}`,
      monthKey: meta.monthKey,
      dateStr: meta.timeStr,
      timestamp: meta.timestamp
    });
  }

  window.quickPickup = async function(itemId, qty, unit) {
    const comp = quickCompanyDefault.value.trim() || pickupCompany.value.trim() || 'Umum / Internal';
    try {
      await processPickup(itemId, qty, unit, comp);
    } catch (e) {
      alert('Gagal mencatat pengambilan: ' + e.message);
    }
  };

  recordPickupBtn.addEventListener('click', async () => {
    try {
      await processPickup(pickupItemSelect.value, pickupQty.value, pickupUnit.value, pickupCompany.value);
      pickupQty.value = '';
    } catch (e) {
      alert('Gagal mencatat pengambilan: ' + e.message);
    }
  });

  function renderPickupsAndReport() {
    const companies = [...new Set(pickupsList.map(p => p.company).filter(Boolean))].sort();
    companySuggestions.innerHTML = companies.map(c => `<option value="${c}">`).join('');

    const curComp = reportCompany.value;
    reportCompany.innerHTML = `<option value="">-- Semua Perusahaan --</option>` +
      companies.map(c => `<option value="${c}">${c}</option>`).join('');
    if (companies.includes(curComp)) reportCompany.value = curComp;

    pickupTableBody.innerHTML = pickupsList.length
      ? pickupsList.slice(0, 30).map(p => `
          <tr>
            <td style="font-size:0.8rem;">${p.dateStr || '-'}</td>
            <td><strong>${p.company}</strong></td>
            <td>${p.itemName}</td>
            <td>${p.takeQty} ${p.takeUnit}</td>
            <td>${formatRp(p.billAmount)}</td>
            <td><span class="badge">${p.remainingStockLabel || '-'}</span></td>
            <td><button class="btn btn-sm btn-delete" onclick="window.deletePickup('${p.id}')">Hapus</button></td>
          </tr>
        `).join('')
      : `<tr><td colspan="7" class="empty-state">Belum ada data pengambilan.</td></tr>`;

    const selMonth = reportMonth.value;
    const selComp = reportCompany.value;
    const filtered = pickupsList.filter(p =>
      (!selMonth || p.monthKey === selMonth) && (!selComp || p.company === selComp)
    );

    const grouped = new Map();
    let totalSmallMassOrVol = 0;
    let totalBill = 0;

    filtered.forEach(p => {
      totalBill += Number(p.billAmount) || 0;
      if (p.smallUnit === 'gram' || p.smallUnit === 'ml') totalSmallMassOrVol += Number(p.takeSmallAmount) || 0;
      const key = `${p.company}__${p.itemId}`;
      const master = itemsList.find(i => i.id === p.itemId);
      const curr = grouped.get(key) || {
        company: p.company,
        itemId: p.itemId,
        itemName: p.itemName,
        smallUnit: p.smallUnit || 'gram',
        totalSmall: 0,
        unitPrice: p.unitPrice || 0,
        bill: 0,
        currentStock: master ? `${master.qty} ${master.unit}` : (p.remainingStockLabel || '-')
      };
      curr.totalSmall += Number(p.takeSmallAmount) || 0;
      curr.bill += Number(p.billAmount) || 0;
      grouped.set(key, curr);
    });

    sumTxCount.textContent = String(filtered.length);
    sumWeight.textContent = `${totalSmallMassOrVol.toLocaleString('id-ID')} g/ml`;
    sumTotalBill.textContent = formatRp(totalBill);

    const rows = [...grouped.values()];
    monthlyReportBody.innerHTML = rows.length
      ? rows.map(r => `
          <tr>
            <td><strong>${r.company}</strong></td>
            <td>${r.itemName}</td>
            <td>${r.totalSmall.toLocaleString('id-ID')} ${r.smallUnit}</td>
            <td><span class="badge">${r.currentStock}</span></td>
            <td><strong>${formatRp(r.bill)}</strong></td>
          </tr>
        `).join('')
      : `<tr><td colspan="5" class="empty-state">Tidak ada pengambilan pada periode/filter ini.</td></tr>`;

    return { rows, totalBill, selMonth, selComp };
  }

  onValue(itemsRef, (snap) => {
    const raw = snap.val();
    itemsList = raw ? Object.entries(raw).map(([id, v]) => ({ id, ...v })).sort((a, b) => (b.timestamp || 0) - (a.timestamp || 0)) : [];
    syncBadge.textContent = 'Terhubung • Sinkron Real-Time';
    renderItems();
    renderPickupsAndReport();
  }, () => {
    syncBadge.textContent = 'Gagal terhubung • Cek Firebase Rules / Config';
  });

  onValue(pickupsRef, (snap) => {
    const raw = snap.val();
    pickupsList = raw ? Object.entries(raw).map(([id, v]) => ({ id, ...v })).sort((a, b) => (b.timestamp || 0) - (a.timestamp || 0)) : [];
    renderPickupsAndReport();
  });

  form.addEventListener('submit', async (e) => {
    e.preventDefault();
    const meta = nowMeta();
    await push(itemsRef, {
      name: nameInput.value.trim(),
      price: Number(priceInput.value),
      qty: Number(qtyInput.value),
      unit: unitSelect.value,
      updatedAt: meta.timeStr,
      timestamp: meta.timestamp
    });
    exitEditMode(true);
  });

  window.editItem = (id) => {
    const item = itemsList.find(i => i.id === id);
    if (!item) return;
    setEditMode(item);
    renderItems();
    window.scrollTo({ top: 0, behavior: 'smooth' });
  };

  window.deleteItem = async (id) => {
    if (!confirm('Hapus bahan baku ini?')) return;
    if (editIdInput.value === id) exitEditMode(true);
    await remove(ref(db, `gudang_bahan_baku/${id}`));
  };

  window.deletePickup = async (id) => {
    if (!confirm('Hapus catatan pengambilan ini?')) return;
    await remove(ref(db, `pengambilan_bahan/${id}`));
  };

  searchInput.addEventListener('input', renderItems);
  reportMonth.addEventListener('change', renderPickupsAndReport);
  reportCompany.addEventListener('change', renderPickupsAndReport);

  openInvoiceBtn.addEventListener('click', () => {
    const snap = renderPickupsAndReport();
    const senderName = senderNameInput.value.trim() || 'PERUSAHAAN PENGIRIM';
    const senderMeta = [senderAddressInput.value.trim(), senderContactInput.value.trim()]
      .filter(Boolean)
      .join(' • ') || 'Alamat & Kontak belum diisi';

    document.getElementById('invSenderName').textContent = senderName;
    document.getElementById('invSenderMeta').textContent = senderMeta;
    document.getElementById('invPeriod').textContent = `Periode: ${snap.selMonth || 'Semua'}`;
    document.getElementById('invCompany').textContent = snap.selComp || 'Semua Perusahaan';
    document.getElementById('invDate').textContent = new Date().toLocaleDateString('id-ID');

    document.getElementById('invBody').innerHTML = snap.rows.length
      ? snap.rows.map(r => `
          <tr>
            <td>${r.itemName}</td>
            <td>${r.totalSmall.toLocaleString('id-ID')} ${r.smallUnit}</td>
            <td>${formatRp(r.unitPrice)} / ${r.smallUnit}</td>
            <td>${r.currentStock}</td>
            <td>${formatRp(r.bill)}</td>
          </tr>
        `).join('')
      : `<tr><td colspan="5" style="text-align:center;">Tidak ada data tagihan.</td></tr>`;

    document.getElementById('invGrandTotal').textContent = formatRp(snap.totalBill);
    invoiceModal.classList.add('open');

    if (autoPrintToggle.value === 'on') {
      requestAnimationFrame(() => {
        setTimeout(() => {
          window.print();
        }, 250);
      });
    }
  });

  closeInvoiceBtn.addEventListener('click', () => invoiceModal.classList.remove('open'));
  invoiceModal.addEventListener('click', (e) => { if (e.target === invoiceModal) invoiceModal.classList.remove('open'); });
</script>

</body>
</html>
