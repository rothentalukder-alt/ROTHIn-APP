<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Rothin Cloud Play Store</title>

<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore.js"></script>

<style>
body{margin:0;font-family:Arial;background:#f1f3f4;}
.header{
  background:white;
  padding:15px;
  display:flex;
  justify-content:space-between;
  align-items:center;
  box-shadow:0 2px 5px rgba(0,0,0,0.1);
}
.logo{font-size:20px;font-weight:bold;color:#34a853;}
.container{
  padding:15px;
  display:grid;
  grid-template-columns:repeat(auto-fill,minmax(160px,1fr));
  gap:15px;
}
.card{
  background:white;
  padding:10px;
  border-radius:12px;
  box-shadow:0 2px 5px rgba(0,0,0,0.1);
  text-align:center;
}
.card img{width:80px;height:80px;border-radius:15px;}
.install-btn{
  background:#34a853;
  color:white;
  padding:6px 12px;
  border:none;
  border-radius:20px;
  cursor:pointer;
}
.admin{
  background:white;
  padding:15px;
  margin:15px;
  border-radius:12px;
}
.admin input{
  width:100%;
  padding:8px;
  margin:5px 0;
}
</style>
</head>

<body>

<div class="header">
  <div class="logo">Rothin Cloud Play Store</div>
</div>

<div class="admin">
  <h3>Add App</h3>
  <input type="text" id="appName" placeholder="App Name">
  <input type="text" id="appIcon" placeholder="Icon URL">
  <button onclick="addApp()">Add App</button>
</div>

<div class="container" id="appContainer"></div>

<script type="module">

// 🔥 তোমার firebaseConfig এখানে বসাও
const firebaseConfig = {
  apiKey: "PASTE_HERE",
  authDomain: "PASTE_HERE",
  projectId: "PASTE_HERE",
  storageBucket: "PASTE_HERE",
  messagingSenderId: "PASTE_HERE",
  appId: "PASTE_HERE"
};

import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
import { getFirestore, collection, addDoc, onSnapshot, doc, updateDoc } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore.js";

const app = initializeApp(firebaseConfig);
const db = getFirestore(app);

const appContainer = document.getElementById("appContainer");

function loadApps(){
  onSnapshot(collection(db,"apps"), (snapshot)=>{
    appContainer.innerHTML="";
    snapshot.forEach((docSnap)=>{
      const data = docSnap.data();
      const id = docSnap.id;

      const card=document.createElement("div");
      card.className="card";
      card.innerHTML=`
        <img src="${data.icon}">
        <h4>${data.name}</h4>
        <div>${data.downloads||0} Downloads</div>
        <button class="install-btn" onclick="installApp('${id}',${data.downloads||0})">Install</button>
      `;
      appContainer.appendChild(card);
    });
  });
}

window.addApp = async function(){
  const name=document.getElementById("appName").value;
  const icon=document.getElementById("appIcon").value;
  if(!name||!icon){alert("Fill all fields");return;}

  await addDoc(collection(db,"apps"),{
    name:name,
    icon:icon,
    downloads:0
  });

  document.getElementById("appName").value="";
  document.getElementById("appIcon").value="";
}

window.installApp = async function(id,currentDownloads){
  const ref = doc(db,"apps",id);
  await updateDoc(ref,{downloads:currentDownloads+1});
  alert("Installed!");
}

loadApps();

</script>

</body>
</html>
