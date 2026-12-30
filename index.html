<!DOCTYPE html>
<html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Hamdan Shoes - Elite</title>
<style>
*{box-sizing:border-box;font-family:'Segoe UI',Arial}body{margin:0;background:linear-gradient(180deg,#0a0a0a,#1a1a1a 40%,#f5e6c8);min-height:100vh;color:#222}
.top{background:linear-gradient(90deg,#000,#2b1d00,#000);color:#d4af37;padding:16px 14px;text-align:center;position:sticky;top:0;z-index:10;box-shadow:0 4px 20px #000}
.top .logo{font-size:42px}.top h1{margin:2px 0;font-size:26px;letter-spacing:2px;color:#fff}.top h1 span{color:#d4af37}.top p{margin:0;color:#d4af37;font-size:12px;letter-spacing:1px}
.wrap{padding:12px;max-width:520px;margin:auto}
.card{background:#fff;border-radius:18px;padding:16px;margin:12px 0;box-shadow:0 8px 25px rgba(0,0,0,.18);border-top:4px solid #d4af37}
h3{margin:0 0 10px;color:#111;border-bottom:1px solid #eee;padding-bottom:8px}
input,select{width:100%;padding:12px;margin:6px 0;border:1px solid #ddd;border-radius:10px;font-size:15px;background:#fafafa}
button{padding:12px 14px;margin:5px 3px;border:0;border-radius:10px;font-size:14px;font-weight:700;cursor:pointer}
.btn-gold{background:linear-gradient(90deg,#d4af37,#f5d67a);color:#000;width:100%}.btn-black{background:#000;color:#fff}.btn-small{background:#eee;color:#000;padding:8px 10px;font-size:12px}
.badge{background:#fff3cd;padding:6px 10px;border-radius:20px;font-size:12px;display:inline-block;margin:2px}
.foot{text-align:center;color:#fff;padding:10px;font-size:12px}
</style></head>
<body>
<div class="top"><div class="logo">👑👟</div><h1>HAMDAN <span>SHOES</span></h1><p>🇧🇭 AL NAQSHA • ANWAR STAR KARRANAH • ELITE COLLECTION</p></div>
<div class="wrap">
<div id="login" class="card"><h3>🔐 Login</h3><input id="u" placeholder="👤 User"><input id="p" type="password" placeholder="🔑 Password"><button class="btn-gold" onclick="login()">LOGIN ➜</button><p style="font-size:12px;text-align:center">admin / 1234 • sale1 / 1111 • sale2 / 2222</p></div>
<div id="app" style="display:none">
<div class="card"><span id="who"></span> <span id="pending"></span><br><button class="btn-small" onclick="changeMyPassword()">🔑 Password Change</button><button class="btn-small" onclick="logout()">🚪 Logout</button></div>

<div class="card"><h3>🛒 New Sale</h3>
<select id="shop"><option>🏪 Shop 1 - Al Naqsha</option><option>🏪 Shop 2 - Anwar Star Karranah</option></select>
<select id="item"></select>
<input id="cust" placeholder="👤 Customer Name"><input id="phone" placeholder="📞 Phone - 33XXXXXX"><input id="addr" placeholder="📍 Address">
<select id="pay"><option>💵 Cash</option><option>📱 BenefitPay</option><option>💳 Card</option></select>
<input id="billDisc" type="number" placeholder="🎁 Bill Discount BD" value="0">
<button class="btn-gold" onclick="doSale()">✅ SALE KARO</button><button class="btn-black" onclick="doReturn()">↩️ Return / Replacement</button></div>

<div class="card"><h3>📦 Stock Balance</h3><div id="stock"></div><br><select id="stockItem"></select><button class="btn-black" onclick="addStock()">➕ Stock Add - Pehla + Naya = Total</button></div>

<div class="card"><h3>✨ New Item Add</h3><input id="nb" placeholder="🏷️ Brand - Hillassy"><select id="nc"></select><button class="btn-small" onclick="addCustomColor()">+ New Color 🎨</button><select id="ns"></select><button class="btn-small" onclick="addCustomSize()">+ Custom Size 📏</button><input id="np" placeholder="💰 Price BD"><input id="nd" placeholder="🎁 Discount Price BD"><button class="btn-gold" onclick="addItem()">➕ ITEM ADD KARO</button></div>

<div class="card" id="adminBox"><h3>👥 Users - Admin Only</h3><div id="users"></div><input id="nu" placeholder="New User"><input id="npass" placeholder="Password"><button class="btn-black" onclick="addUser()">Add User</button></div>

<div class="card"><h3>📊 Daily Sale / Customers</h3><div id="sales"></div><button class="btn-black" onclick="loadSheet()">📊 Sheet Se Daily Sale Dekho</button><pre id="sheet" style="white-space:pre-wrap"></pre></div>
</div></div>
<div class="foot">👑 Hamdan Shoes • Instagram @Abu_Alanwar10 • شكراً لكم! Thank You ❤️</div>
<script>
const SHEET_URL="https://script.google.com/macros/s/AKfycbweBhiWWkGcd5kG5g4BrW0pwW3pp0vrkNThFYhNe3houkuxjPAIErLoyRq3JrJxaFZuiQ/exec";
let users=JSON.parse(localStorage.getItem("hs_users")||'[{"user":"admin","pass":"1234","role":"admin"},{"user":"sale1","pass":"1111","role":"sale"},{"user":"sale2","pass":"2222","role":"sale"}]');
let items=JSON.parse(localStorage.getItem("hs_items")||'[{"code":"HS-001","brand":"Hillassy","color":"Black","size":"40-45","price":8,"disc":8,"qty":20},{"code":"HS-002","brand":"Hillassy","color":"White","size":"40-45","price":8,"disc":8,"qty":20},{"code":"HS-003","brand":"Hillassy","color":"Brown","size":"40-45","price":8,"disc":8,"qty":20},{"code":"HS-004","brand":"Hillassy","color":"Blue","size":"40-45","price":8,"disc":8,"qty":20}]');
let sales=JSON.parse(localStorage.getItem("hs_sales")||"[]");
let pending=JSON.parse(localStorage.getItem("hs_pending")||"[]");
let currentUser=null;
let allSizes=JSON.parse(localStorage.getItem("hs_sizes")||JSON.stringify(Array.from({length:32},(_,i)=>19+i)));
let allColors=JSON.parse(localStorage.getItem("hs_colors")||'["Black","White","Brown","Blue","Red","Green","Beige","Grey","Mustard","Olive"]');
function fillSizes(){ns.innerHTML=allSizes.map(s=>`<option value="${s}">${s}</option>`).join("")+`<option value="40-45">40-45</option>`;}
function addCustomSize(){let s=prompt("Kaunsa Size? Jaise 51");if(!s)return;if(!allSizes.includes(s)){allSizes.push(s);localStorage.setItem("hs_sizes",JSON.stringify(allSizes));}fillSizes();ns.value=s;alert("Size "+s+" Save ✅");}
function fillColors(){nc.innerHTML=allColors.map(c=>`<option value="${c}">${c}</option>`).join("");}
function addCustomColor(){let c=prompt("Naya Color? Jaise Maroon");if(!c)return;if(!allColors.includes(c)){allColors.push(c);localStorage.setItem("hs_colors",JSON.stringify(allColors));}fillColors();nc.value=c;alert("Color "+c+" Save ✅");}
function save(){localStorage.setItem("hs_users",JSON.stringify(users));localStorage.setItem("hs_items",JSON.stringify(items));localStorage.setItem("hs_sales",JSON.stringify(sales));localStorage.setItem("hs_pending",JSON.stringify(pending));}
function login(){let f=users.find(x=>x.user==u.value&&x.pass==p.value);if(!f)return alert("Galat User / Password");currentUser=f;document.getElementById("login").style.display="none";document.getElementById("app").style.display="block";who.innerText="👋 Logged in: "+currentUser.user+" • "+(currentUser.role=="admin"?"👑 Admin":"🛒 Sale");adminBox.style.display=currentUser.role=="admin"?"block":"none";render();}
function logout(){location.reload();}
function changeMyPassword(){let o=prompt("Purana Password");if(o!==currentUser.pass)return alert("Purana Galat Hai");let n=prompt("Naya Password");if(!n||n.length<4)return alert("Kam se kam 4");currentUser.pass=n;save();alert("Password Change ✅");}
function changeUserPassword(i){let n=prompt("Naya Password - "+users[i].user);if(!n||n.length<4)return;users[i].pass=n;save();render();alert("Ho Gaya ✅");}
function addUser(){users.push({user:nu.value,pass:npass.value,role:"sale"});save();render();}
function addItem(){if(!nb.value)return alert("Brand likho");let q=parseInt(prompt("Kitni Qty Aayi Hai? - "+nb.value+" "+nc.value,"0"))||0;let old=items.find(x=>x.brand==nb.value&&x.color==nc.value&&x.size==ns.value);if(old){alert("Pehla: "+old.qty+" + Naya: "+q+" = Total: "+(old.qty+q));old.qty+=q;}else{items.push({code:"HS-"+String(items.length+1).padStart(3,"0"),brand:nb.value,color:nc.value,size:ns.value,price:+np.value,disc:+nd.value||+np.value,qty:q});alert("Naya Item ✅ Qty: "+q);}save();render();}
function addStock(){let it=items[stockItem.value];let q=parseInt(prompt("Kitna Maal Aaya? Pehla Balance: "+it.qty,"0"))||0;alert("Pehla: "+it.qty+" + Naya: "+q+" = Total: "+(it.qty+q));it.qty+=q;save();render();}
function render(){fillSizes();fillColors();item.innerHTML=items.map((x,i)=>`<option value="${i}">👟 ${x.code} ${x.brand} ${x.color} Size ${x.size} - ${x.disc} BD (Stock ${x.qty})</option>`).join("");stock.innerHTML=items.map(x=>`<span class="badge">👟 ${x.code} ${x.brand} ${x.color} - <b>${x.qty}</b> ${x.qty<=3?"⚠️ Low":""}</span>`).join("");stockItem.innerHTML=items.map((x,i)=>`<option value="${i}">${x.code} ${x.brand} ${x.color} - Pehla: ${x.qty}</option>`).join("");document.getElementById("users").innerHTML=users.map((x,i)=>`${x.user} (${x.role}) <button class="btn-small" onclick="changeUserPassword(${i})">Change Password</button><br>`).join("");sales.innerHTML=sales.slice(-15).reverse().map(s=>`${s.date} ${s.shop} ${s.code} ${s.price} BD ${s.customer}<br>`).join("");document.getElementById("pending").innerText=pending.length?("⚠️ "+pending.length+" Pending"):"✅ Sync";}
function sendSheet(d){if(!navigator.onLine){pending.push(d);save();render();return;}fetch(SHEET_URL,{method:"POST",mode:"no-cors",body:JSON.stringify(d)}).catch(()=>{pending.push(d);save();render();});}
window.addEventListener("online",()=>{if(!pending.length)return;pending.forEach(s=>fetch(SHEET_URL,{method:"POST",mode:"no-cors",body:JSON.stringify(s)}));pending=[];save();render();alert("✅ Sab Sync Ho Gayi");});
function bill(s){let txt=`👑 HAMDAN SHOES 🇧🇭\n${s.shop}\n${s.code} ${s.brand} ${s.color} ${s.size}\nPrice: ${s.price} BD\nPayment: ${s.pay}\nCustomer: ${s.customer} ${s.phone}\nشكراً لكم! Thank you!\nInstagram: @Abu_Alanwar10`;if(confirm(txt+"\n\nOK = WhatsApp, Cancel = Print")){window.open("https://wa.me/"+s.phone.replace(/\D/g,"")+"?text="+encodeURIComponent(txt));}else{let w=window.open("");w.document.write("<pre>"+txt+"</pre>");w.print();}}
function doSale(){let it=items[item.value];if(it.qty<=0)return alert("Stock Khatam");it.qty--;let price=(+it.disc)-(+billDisc.value||0);let s={date:new Date().toLocaleString(),shop:shop.value,code:it.code,brand:it.brand,color:it.color,size:it.size,price:price,customer:cust.value,phone:phone.value,addr:addr.value,pay:pay.value};sales.push(s);save();sendSheet(s);render();bill(s);}
function doReturn(){let it=items[item.value];it.qty++;let s={date:new Date().toLocaleString(),shop:shop.value,code:it.code,brand:it.brand,color:it.color,size:it.size,price:-it.disc,customer:cust.value+" RETURN",phone:phone.value};sales.push(s);save();sendSheet(s);render();alert("Return Ho Gaya ✅");}
function loadSheet(){fetch(SHEET_URL).then(r=>r.text()).then(t=>sheet.innerText=t).catch(()=>alert("Net Chahiye"));}
fillSizes();fillColors();
</script></body></html>
