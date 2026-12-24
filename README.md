<!doctype html>
<html lang="bn">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Devi restaurant</title>
<meta name="claude:search" content="রেস্টুরেন্টের বাংলা মেনু ও অর্ডার পেজ। খাবার ও দাম দেখে কার্টে যোগ করে WhatsApp-এ অর্ডার পাঠানো যায়। Restaurant menu with WhatsApp ordering, green and turmeric design.">
<link href="https://fonts.googleapis.com/css2?family=Baloo+Da+2:wght@600;800&family=Hind+Siliguri:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#fbfcf7;--ink:#17301f;--mute:#56685b;--leaf:#135c38;--on:#fff;--haldi:#f2b21b;--line:#d5ddd0;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){color-scheme:dark;--bg:#0f1c14;--ink:#edf3e8;--mute:#a6b7aa;--leaf:#58c48a;--on:#08180e;--line:#2b4034}}
:root[data-theme="dark"]{color-scheme:dark;--bg:#0f1c14;--ink:#edf3e8;--mute:#a6b7aa;--leaf:#58c48a;--on:#08180e;--line:#2b4034}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.6 "Hind Siliguri",sans-serif}
main{max-width:640px;margin:auto;padding:0 18px 40px}
header{background:var(--haldi);color:#17301f;text-align:center;padding:36px 18px 28px;border-radius:0 0 50% 50%/0 0 30px 30px}
h1,h2{font-family:"Baloo Da 2",sans-serif;line-height:1.3;margin:0}
h1{font-size:2.6rem;font-weight:800}
h2{margin:30px 0 4px;color:var(--leaf)}
.row{display:flex;align-items:center;gap:10px;padding:12px 0;border-bottom:1px solid var(--line)}
.row b{flex:1;font-weight:600}
.price{color:var(--mute);white-space:nowrap}
button,.send{font:600 1rem "Hind Siliguri",sans-serif;border:0;border-radius:8px;background:var(--leaf);color:var(--on);cursor:pointer}
button{width:36px;height:36px}
.qty{min-width:20px;text-align:center}
input,textarea{width:100%;margin:6px 0;padding:11px;font:inherit;background:var(--bg);color:var(--ink);border:1px solid var(--line);border-radius:8px}
.total{font:800 1.5rem "Baloo Da 2",sans-serif}
.send{display:block;width:100%;padding:14px;text-align:center;text-decoration:none}
#msg{color:var(--mute)}
:focus-visible{outline:3px solid var(--haldi);outline-offset:2px}
</style>
</head>
<body>
<header><h1 id="name"></h1><div>মেনু থেকে বেছে নিন, WhatsApp-এ অর্ডার করুন</div></header>
<main>
<div id="menu"></div>
<h2>আপনার অর্ডার</h2>
<div class="total" id="total"></div>
<input id="table" readonly hidden placeholder="টেবিল নম্বর (রেস্টুরেন্টে বসে থাকলে)" aria-label="টেবিল নম্বর">
<input id="cust" placeholder="আপনার নাম" autocomplete="name">
<textarea id="addr" rows="2" placeholder="ডেলিভারি ঠিকানা (হোম ডেলিভারির জন্য)"></textarea>
<a class="send" id="send" href="#" target="_blank" rel="noopener">WhatsApp-এ অর্ডার পাঠান</a>
<p id="msg" role="status"></p>
<p id="contact"></p>
</main>
<script>
// ===== শুধু এই অংশটি বদলান =====
const NAME = "Devi restaurant";
const PHONE = "918967732955"; // দেশের কোডসহ, + ছাড়া। যেমন 8801XXXXXXXXX বা 91XXXXXXXXXX
const CUR = "₹";
const MENU = {
  "মেনু": [["Chicken biryani",120],["Momo",30],["Chaomin",30],["Egg roll",30]]
};
// =================================
const $ = id => document.getElementById(id);
const items = Object.values(MENU).flat(), qty = items.map(() => 0);
const bn = n => n.toLocaleString("bn-BD");
$("name").textContent = NAME;
$("contact").textContent = PHONE ? "WhatsApp: +" + PHONE : "WhatsApp নম্বর এখনো যোগ করা হয়নি";
let i = 0;
for (const [cat, list] of Object.entries(MENU)) {
  $("menu").insertAdjacentHTML("beforeend", `<h2>${cat}</h2>` + list.map(([n,p]) => {
    const k = i++;
    return `<div class="row"><b>${n}</b><span class="price">${CUR}${bn(p)}</span><button data-k="${k}" data-d="-1" aria-label="${n} কমান">−</button><span class="qty" id="q${k}">০</span><button data-k="${k}" data-d="1" aria-label="${n} যোগ করুন">+</button></div>`;
  }).join(""));
}
function update() {
  let total = 0, lines = [];
  items.forEach(([n,p], k) => {
    $("q"+k).textContent = bn(qty[k]);
    if (qty[k]) { total += p*qty[k]; lines.push(`• ${n} × ${bn(qty[k])} = ${CUR}${bn(p*qty[k])}`); }
  });
  $("total").textContent = "মোট: " + CUR + bn(total);
  const text = `নতুন অর্ডার - ${NAME}\n\n${lines.join("\n")}\n\nমোট: ${CUR}${bn(total)}`
    + [["table",""],["cust","নাম: "],["addr","ঠিকানা: "]].map(([id,label]) => !$(id).hidden && $(id).value.trim() ? `\n${label}${$(id).value.trim()}` : "").join("");
  $("send").href = "https://wa.me/" + PHONE + "?text=" + encodeURIComponent(text);
}
$("menu").onclick = e => {
  const b = e.target.closest("button");
  if (!b) return;
  const k = +b.dataset.k;
  qty[k] = Math.max(0, qty[k] + +b.dataset.d);
  $("msg").textContent = "";
  update();
};
$("table").oninput = $("cust").oninput = $("addr").oninput = update;
function fromLink() {
  const m = location.hash.match(/^#table-(\d+)$/);
  $("table").value = m ? "টেবিল নম্বর: " + m[1] : "";
  $("table").hidden = !m;
  $("addr").hidden = !!m;
  update();
}
window.addEventListener("hashchange", fromLink);
$("send").onclick = e => {
  const ok = qty.some(Boolean) && ($("table").value.trim() || ($("cust").value.trim() && $("addr").value.trim()));
  $("msg").textContent = ok ? "" : "অন্তত একটি খাবার বেছে নিন, আর টেবিলের QR স্ক্যান করুন অথবা নাম ও ঠিকানা লিখুন।";
  if (!ok) e.preventDefault();
};
fromLink();
</script>
</body>
</html>
