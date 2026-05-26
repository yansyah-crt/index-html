<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kasir Simple</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:sans-serif;background:#f5f5f5;display:flex;justify-content:center;padding:20px;min-height:100vh}
.wrap{display:grid;grid-template-columns:1fr 280px;gap:0;border:1px solid #ddd;border-radius:10px;overflow:hidden;width:100%;max-width:800px;background:#fff}
.left{padding:14px;background:#f9f9f9}
.search{width:100%;padding:8px 10px;margin-bottom:12px;border:1px solid #ddd;border-radius:6px;font-size:13px}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(110px,1fr));gap:8px}
.pcard{background:#fff;border:1px solid #ddd;border-radius:8px;padding:10px 8px;cursor:pointer;text-align:center;transition:border-color 0.15s}
.pcard:hover{border-color:#333}
.pname{font-size:12px;font-weight:600;color:#222;margin-bottom:2px}
.pprice{font-size:11px;color:#777}
.right{display:flex;flex-direction:column;border-left:1px solid #ddd;background:#fff}
.cart-head{padding:12px;border-bottom:1px solid #ddd;display:flex;justify-content:space-between;align-items:center}
.cart-title{font-weight:600;font-size:14px}
.clr{font-size:11px;color:#999;cursor:pointer;border:none;background:none;font-family:inherit}
.clr:hover{color:#e00}
.items{flex:1;overflow-y:auto;padding:8px 12px;min-height:180px;max-height:280px}
.empty{color:#bbb;font-size:12px;padding:30px 0;text-align:center}
.item{display:flex;justify-content:space-between;align-items:center;padding:7px 0;border-bottom:1px solid #f0f0f0;gap:6px}
.iname{font-size:12px;color:#222;flex:1;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.iqty{display:flex;align-items:center;gap:4px}
.qb{width:20px;height:20px;border:1px solid #ddd;border-radius:4px;background:none;cursor:pointer;font-size:14px;display:flex;align-items:center;justify-content:center;color:#555;line-height:1}
.qb:hover{border-color:#333;color:#000}
.qn{font-size:12px;min-width:18px;text-align:center}
.isubt{font-size:11px;color:#666;white-space:nowrap}
.totals{padding:10px 12px;border-top:1px solid #ddd;display:flex;flex-direction:column;gap:5px}
.trow{display:flex;justify-content:space-between;font-size:12px;color:#777}
.trow.grand{font-size:15px;font-weight:700;color:#111;padding-top:6px;border-top:1px solid #ddd;margin-top:2px}
.pay-area{padding:12px;border-top:1px solid #ddd;display:flex;flex-direction:column;gap:7px}
.cash-row{display:flex;align-items:center;gap:6px}
.cash-row label{font-size:12px;color:#777;white-space:nowrap}
.cash-row input{flex:1;font-size:13px;text-align:right;padding:6px 8px;border:1px solid #ddd;border-radius:6px;width:0}
.change-row{font-size:12px;display:flex;justify-content:space-between;color:#777}
.change-val{font-weight:600;color:#2a7}
.change-val.neg{color:#e44}
.pay-btn{width:100%;padding:10px;font-size:14px;font-weight:700;font-family:inherit;background:#111;color:#fff;border:none;border-radius:8px;cursor:pointer}
.pay-btn:disabled{opacity:0.25;cursor:not-allowed}
.pay-btn:not(:disabled):hover{background:#333}
.toast{padding:7px 12px;border-radius:20px;font-size:12px;font-weight:600;text-align:center;display:none}
.toast.ok{background:#e6f7ee;color:#1a7a40;border:1px solid #a0d9b8}
.toast.err{background:#fdecea;color:#c0392b;border:1px solid #f0b0a8}
</style>
</head>
<body>
<div class="wrap">
  <div class="left">
    <input class="search" placeholder="Cari produk..." oninput="filterProd(this.value)">
    <div class="grid" id="pgrid"></div>
  </div>
  <div class="right">
    <div class="cart-head">
      <span class="cart-title">Keranjang</span>
      <button class="clr" onclick="clearCart()">Hapus semua</button>
    </div>
    <div class="items" id="items"><div class="empty">Belum ada item</div></div>
    <div class="totals">
      <div class="trow"><span>Subtotal</span><span id="subt">Rp 0</span></div>
      <div class="trow"><span>PPN 11%</span><span id="tax">Rp 0</span></div>
      <div class="trow grand"><span>Total</span><span id="grand">Rp 0</span></div>
    </div>
    <div class="pay-area">
      <div class="cash-row">
        <label>Bayar Rp</label>
        <input type="number" id="paid" placeholder="0" oninput="calcChange()" min="0">
      </div>
      <div class="change-row">
        <span>Kembalian</span>
        <span class="change-val" id="chgval">—</span>
      </div>
      <button class="pay-btn" id="paybtn" onclick="processPayment()" disabled>Proses Pembayaran</button>
      <div class="toast" id="toast"></div>
    </div>
  </div>
</div>

<script>
const products = [
  {id:1, name:'kontol goreng',   price:18000},
  {id:2, name:'Mie Goreng',    price:15000},
  {id:3, name:'Ayam Bakar',    price:25000},
  {id:4, name:'Gado-Gado',     price:16000},
  {id:5, name:'Es Teh',        price:5000},
  {id:6, name:'Kopi',          price:8000},
  {id:7, name:'Jus Jeruk',     price:10000},
  {id:8, name:'Bakso',         price:14000},
  {id:9, name:'Pisang Goreng', price:8000},
  {id:10,name:'Tempe Goreng',  price:6000},
];

const fmt = n => 'Rp ' + Math.round(n).toLocaleString('id-ID');
let cart = [];
let grand = 0;

function filterProd(q) {
  const f = products.filter(p => p.name.toLowerCase().includes(q.toLowerCase()));
  renderProds(f);
}

function renderProds(list) {
  document.getElementById('pgrid').innerHTML = (list || products).map(p =>
    `<div class="pcard" onclick="addItem(${p.id})">
      <div class="pname">${p.name}</div>
      <div class="pprice">${fmt(p.price)}</div>
    </div>`
  ).join('');
}

function addItem(id) {
  const p = products.find(x => x.id === id);
  const ex = cart.find(c => c.id === id);
  if (ex) ex.qty++;
  else cart.push({...p, qty: 1});
  render();
}

function changeQty(id, d) {
  const i = cart.findIndex(c => c.id === id);
  if (i < 0) return;
  cart[i].qty += d;
  if (cart[i].qty <= 0) cart.splice(i, 1);
  render();
}

function clearCart() { cart = []; render(); }

function render() {
  const el = document.getElementById('items');
  if (!cart.length) {
    el.innerHTML = '<div class="empty">Belum ada item</div>';
  } else {
    el.innerHTML = cart.map(c => `
      <div class="item">
        <span class="iname">${c.name}</span>
        <div class="iqty">
          <button class="qb" onclick="changeQty(${c.id},-1)">−</button>
          <span class="qn">${c.qty}</span>
          <button class="qb" onclick="changeQty(${c.id},1)">+</button>
        </div>
        <span class="isubt">${fmt(c.price * c.qty)}</span>
      </div>`).join('');
  }

  const sub = cart.reduce((s, c) => s + c.price * c.qty, 0);
  const tax = sub * 0.11;
  grand = sub + tax;

  document.getElementById('subt').textContent = fmt(sub);
  document.getElementById('tax').textContent = fmt(tax);
  document.getElementById('grand').textContent = fmt(grand);
  document.getElementById('paid').value = '';
  document.getElementById('chgval').textContent = '—';
  document.getElementById('chgval').className = 'change-val';
  document.getElementById('paybtn').disabled = !cart.length;
}

function calcChange() {
  const paid = parseFloat(document.getElementById('paid').value) || 0;
  const chg = paid - grand;
  const el = document.getElementById('chgval');
  if (!paid) { el.textContent = '—'; el.className = 'change-val'; return; }
  el.textContent = fmt(Math.abs(chg));
  el.className = 'change-val' + (chg < 0 ? ' neg' : '');
}

function processPayment() {
  const paid = parseFloat(document.getElementById('paid').value) || 0;
  if (paid < grand) { showToast('Uang bayar kurang!', true); return; }
  showToast('Transaksi berhasil!');
  clearCart();
  document.getElementById('paid').value = '';
}

function showToast(msg, err) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.className = 'toast ' + (err ? 'err' : 'ok');
  t.style.display = 'block';
  setTimeout(() => t.style.display = 'none', 2000);
}

renderProds();
</script>
</body>
</html>
