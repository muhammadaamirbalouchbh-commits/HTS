<!DOCTYPE html>
<html><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Hamdan Shoes</title>
<style>body{font-family:Arial;margin:10px;background:#f5f5f5}button{padding:10px;margin:4px;background:#000;color:#fff;border:0;border-radius:8px}input,select{padding:10px;margin:4px;width:92%} .card{background:#fff;padding:12px;margin:10px 0;border-radius:12px}</style></head>
<body>
<h2>👟 Hamdan Shoes 🇧🇭</h2>
<div id="login" class="card"><h3>Login</h3><input id="u" placeholder="User"><input id="p" type="password" placeholder="Password"><button onclick="login()">Login</button></div>
<div id="app" style="display:none">
<div class="card"><span id="who"></span> <button onclick="changeMyPassword()">🔑 Password Change</button><button onclick="logout()">Logout</button><div id="pending"></div></div>
<div class="card"><h3>Sale</h3>
<select id="shop"><option>Shop 1 - Al Naqsha</option><option>Shop 2 - Anwar Star Karranah</option></select>
<select id="item"></select>
<input id="cust" placeholder="Customer Name"><input id="phone" placeholder="Phone"><input id="addr" placeholder="Address">
<select id="pay"><option>Cash</option><option>BenefitPay</option><option>Card</option></select>
<input id="billDisc" type="number" placeholder="Bill Discount BD" value="0">
<button onclick="doSale()">✅ Sale Karo</button><button onclick="doReturn()">↩️ Return / Replacement</button></div>
<div class="card"><h3>Stock</h3><div id="stock"></div></div>
<div class="card"><h3>New Item Add</h3><input id="nb" placeholder="Brand"><input id="nc" placeholder="Color"><input id="ns" placeholder="Size 40-45"><input id="np" placeholder="Price BD"><input id="nd" placeholder="Discount Price BD"><button onclick="addItem()">Add Item</button></div>
<div class="card" id="adminBox"><h3>Users (Admin Only)</h3><div id="users"></div><input id="nu" placeholder="New User"><input id="npass" placeholder="Password"><button onclick="addUser()">Add User</button></div>
<div class="card"><h3>Customers / Daily Sale</h3><div id="sales"></div><button onclick="loadSheet()">📊 Sheet Se Daily Sale Dekho</button><pre id="sheet"></pre></div>
</div>
<script>
const SHEET_URL="https://script.google.com/macros/s/AKfycbweBhiWWkGcd5kG5g4BrW0pwW3pp0vrkNThFYhNe3houkuxjPAIErLoyRq3JrJxaFZuiQ/exec";
let users=JSON.parse(localStorage.getItem("hs_users")||'[{"user":"admin","pass":"1234","role":"admin"},{"user":"sale1","pass":"1111","role":"sale"},{"user":"sale2","pass":"2222","role":"sale"}]');
let items=JSON.parse(localStorage.getItem("hs_items")||'[{"code":"HS-001","brand":"Hillassy","color":"Black","size":"40-45","price":8,"disc":8,"qty":20},{"code":"HS-002","brand":"Hillassy","color":"White","size":"40-45","price":8,"disc":8,"qty":20},{"code":"HS-003","brand":"Hillassy","color":"Brown","size":"40-45","price":8,"disc":8,"qty":20},{"code":"HS-004","brand":"Hillassy","color":"Blue","size":"40-45","price":8,"disc":8,"qty":20}]');
let sales=JSON.parse(localStorage.getItem("hs_sales")||"[]");
let pending=JSON.parse(localStorage.getItem("hs_pending")||"[]");
let currentUser=null;
function save(){localStorage.setItem("hs_users",JSON.stringify(users));localStorage.setItem("hs_items",JSON.stringify(items));localStorage.setItem("hs_sales",JSON.stringify(sales));localStorage.setItem("hs_pending",JSON.stringify(pending));}
function login(){let f=users.find(x=>x.user==u.value&&x.pass==p.value);if(!f)return alert("Galat User / Password");currentUser=f;loginBox();render();}
function loginBox(){document.getElementById("login").style.display="none";document.getElementById("app").style.display="block";who.innerText="Logged in: "+currentUser.user;adminBox.style.display=currentUser.role=="admin"?"block":"none";}
function logout(){location.reload();}
function changeMyPassword(){let o=prompt("Purana Password");if(o!==currentUser.pass)return alert("Purana Galat Hai");let n=prompt("Naya Password");if(!n||n.length<4)return alert("Kam se kam 4");currentUser.pass=n;save();alert("Password Change Ho Gaya ✅");}
function changeUserPassword(i){let n=prompt("Naya Password - "+users[i].user);if(!n||n.length<4)return;users[i].pass=n;save();render();alert("Ho Gaya ✅");}
function addUser(){users.push({user:nu.value,pass:npass.value,role:"sale"});save();render();}
function addItem(){items.push({code:"HS-"+String(items.length+1).padStart(3,"0"),brand:nb.value,color:nc.value,size:ns.value,price:+np.value,disc:+nd.value||+np.value,qty:20});save();render();alert("Item Add Ho Gaya");}
function render(){
 item.innerHTML=items.map((x,i)=>`<option value="${i}">${x.code} ${x.brand} ${x.color} ${x.size} - ${x.disc} BD (Stock ${x.qty})</option>`).join("");
 stock.innerHTML=items.map(x=>`${x.code} ${x.brand} ${x.color} - Stock: <b>${x.qty}</b> ${x.qty<=3?"⚠️ Low Stock":""}<br>`).join("");
 usersDiv(); sales.innerHTML=sales.slice(-20).reverse().map(s=>`${s.date} ${s.shop} ${s.code} ${s.price} BD ${s.customer} ${s.phone}<br>`).join("");
 pendingDiv();
}
function usersDiv(){document.getElementById("users").innerHTML=users.map((x,i)=>`${x.user} (${x.role}) <button onclick="changeUserPassword(${i})">Change Password</button><br>`).join("");}
function pendingDiv(){document.getElementById("pending").innerText=pending.length?("⚠️ "+pending.length+" Sale Pending - Net Aate Hi Sync Hogi"):"✅ Sab Sync Hai";}
function sendSheet(d){if(!navigator.onLine){pending.push(d);save();pendingDiv();return;}fetch(SHEET_URL,{method:"POST",mode:"no-cors",body:JSON.stringify(d)}).catch(()=>{pending.push(d);save();pendingDiv();});}
window.addEventListener("online",()=>{if(!pending.length)return;pending.forEach(s=>fetch(SHEET_URL,{method:"POST",mode:"no-cors",body:JSON.stringify(s)}));pending=[];save();pendingDiv();alert("✅ Sab Pending Sale Sync Ho Gayi");});
function bill(s){let txt=`Hamdan Shoes\n${s.shop}\n${s.code} ${s.brand} ${s.color} ${s.size}\nPrice: ${s.price} BD\nPayment: ${s.pay}\nCustomer: ${s.customer} ${s.phone}\nشكراً لكم! Thank you for shopping!\nInstagram: @Abu_Alanwar10`;
 if(confirm(txt+"\n\nOK = WhatsApp pe bhejo, Cancel = Print")){window.open("https://wa.me/"+s.phone.replace(/\D/g,"")+"?text="+encodeURIComponent(txt));}else{let w=window.open("");w.document.write("<pre>"+txt+"</pre>");w.print();}}
function doSale(){let it=items[item.value];if(it.qty<=0)return alert("Stock Khatam");it.qty--;let price=(+it.disc)-(+billDisc.value||0);
 let s={date:new Date().toLocaleString(),shop:shop.value,code:it.code,brand:it.brand,color:it.color,size:it.size,price:price,customer:cust.value,phone:phone.value,addr:addr.value,pay:pay.value};sales.push(s);save();sendSheet(s);render();bill(s);}
function doReturn(){let it=items[item.value];it.qty++;let s={date:new Date().toLocaleString(),shop:shop.value,code:it.code,brand:it.brand,color:it.color,size:it.size,price:-it.disc,customer:cust.value+" RETURN",phone:phone.value};sales.push(s);save();sendSheet(s);render();alert("Return Ho Gaya, Stock Wapas Aa Gaya");}
function loadSheet(){fetch(SHEET_URL).then(r=>r.text()).then(t=>sheet.innerText=t).catch(()=>alert("Net Chahiye Sheet Ke Liye"));}
</script></body></html>
