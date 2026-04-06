# Sjejeoem
Akmekekr
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Project Registration</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
body{font-family:Arial;background:#f4f4f4;margin:0;padding:0}
.container{width:90%;margin:auto;padding:20px;background:#fff;margin-top:20px;border-radius:10px;box-shadow:0 0 10px #ddd}
h2{text-align:center;color:#333}
select,input,button{width:100%;padding:10px;margin-top:10px;font-size:16px;border-radius:5px;border:1px solid #aaa}
button{background:#007bff;color:#fff;border:none;cursor:pointer}
button:hover{background:#0056b3}
.hidden{display:none}
.admin-btn{background:#28a745}
.error{color:red;font-size:14px}
.order-box{background:#fafafa;border:1px solid #ddd;padding:10px;margin-top:10px;border-radius:5px}
</style>
</head>

<body>

<div class="container" id="userSection">
<h2>Select Project Plan</h2>

<label>Choose Project</label>
<select id="projectSelect">
<option value="">Select</option>
<option value="1">Project 1 - 50 Pages</option>
<option value="2">Project 2 - 90 Pages</option>
<option value="3">Project 3 - 120 Pages</option>
</select>

<label>Registration Fees (Auto)</label>
<input type="text" id="feesBox" disabled>

<label>Your Address</label>
<textarea id="address" placeholder="Enter Full Address"></textarea>

<label>Upload Payment Screenshot</label>
<input type="file" id="paymentImg">

<label>Enter UTR Number</label>
<input type="text" id="utr">

<button onclick="submitForm()">Submit</button>
<button class="admin-btn" onclick="openAdmin()">Admin Login</button>

</div>

<!-- ADMIN PANEL -->
<div class="container hidden" id="adminPanel">
<h2>Admin Panel</h2>

<h3>Update Project Fees</h3>
<p>Project 1 Fees</p><input id="f1">
<p>Project 2 Fees</p><input id="f2">
<p>Project 3 Fees</p><input id="f3">

<p>UPI ID</p>
<input id="upi">

<button onclick="saveAdmin()">Save Settings</button>

<h3>All Orders</h3>
<div id="orders"></div>

<button onclick="logout()">Logout</button>
</div>

<script>

// DEFAULT SETTINGS
let settings = {
fees: {1:499, 2:899, 3:1199},
upi: "Q13558531@ybl",
orders:[]
};

if(localStorage.getItem("siteData")){
settings = JSON.parse(localStorage.getItem("siteData"));
}

document.getElementById("projectSelect").addEventListener("change", ()=>{
let v = document.getElementById("projectSelect").value;
document.getElementById("feesBox").value = v ? settings.fees[v]+" Rs" : "";
});

// SUBMIT ORDER
function submitForm(){
let project = document.getElementById("projectSelect").value;
let address = document.getElementById("address").value;
let utr = document.getElementById("utr").value;

if(!project || !address || !utr){
alert("Please fill all fields");
return;
}

let order = {
project: project,
fees: settings.fees[project],
address: address,
utr: utr,
time: new Date().toLocaleString()
};

settings.orders.push(order);
localStorage.setItem("siteData", JSON.stringify(settings));

alert("Order Submitted Successfully! Admin notified.");
}

// ADMIN PANEL
function openAdmin(){
let pass = prompt("Enter Admin Password");
if(pass === "admin123"){
document.getElementById("userSection").classList.add("hidden");
document.getElementById("adminPanel").classList.remove("hidden");
loadAdminData();
}else{
alert("Wrong Password");
}
}

function loadAdminData(){
document.getElementById("f1").value = settings.fees[1];
document.getElementById("f2").value = settings.fees[2];
document.getElementById("f3").value = settings.fees[3];
document.getElementById("upi").value = settings.upi;

let o = "";
settings.orders.forEach((x,i)=>{
o += `<div class='order-box'>
<b>Project:</b> ${x.project}<br>
<b>Fees:</b> ${x.fees}<br>
<b>Address:</b> ${x.address}<br>
<b>UTR:</b> ${x.utr}<br>
<b>Time:</b> ${x.time}
</div>`;
});
document.getElementById("orders").innerHTML = o;
}

function saveAdmin(){
settings.fees[1] = document.getElementById("f1").value;
settings.fees[2] = document.getElementById("f2").value;
settings.fees[3] = document.getElementById("f3").value;
settings.upi = document.getElementById("upi").value;

localStorage.setItem("siteData", JSON.stringify(settings));
alert("Updated!");
}

function logout(){
location.reload();
}

</script>

</body>
</html>
