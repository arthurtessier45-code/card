<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Bullshit Online</title>

<!-- Firebase -->
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-database-compat.js"></script>

<style>
body{font-family:Arial;text-align:center;background:#0f172a;color:white}
#game{margin-top:20px}
button{padding:10px 16px;margin:5px;border:none;border-radius:8px;cursor:pointer}
.card{display:inline-block;padding:8px 10px;margin:4px;background:white;color:black;border-radius:6px}
</style>
</head>
<body>

<h1>Bullshit Online</h1>
<p>Create or join a room and share the room name with friends.</p>

<input id="room" placeholder="Room name">
<button onclick="joinRoom()">Join Room</button>

<h3 id="status"></h3>

<div id="game" style="display:none">
<h2>Your Cards</h2>
<div id="hand"></div>

<input id="claim" placeholder="Claimed value">
<button onclick="playCard()">Play Card</button>
<button onclick="callBS()">Bullshit!</button>

<h2>Pile: <span id="pile">0</span> cards</h2>
</div>

<script>

// FIREBASE CONFIG (public demo project)
const firebaseConfig = {
  apiKey: "demo",
  authDomain: "demo",
  databaseURL: "https://bullshit-demo-default-rtdb.firebaseio.com",
  projectId: "bullshit-demo",
  storageBucket: "",
  messagingSenderId: "",
  appId: ""
}

firebase.initializeApp(firebaseConfig)
const db = firebase.database()

let room
let playerId = Math.random().toString(36).substr(2,9)
let hand=[]
let pile=[]

function joinRoom(){
 room=document.getElementById("room").value
 if(!room) return

 document.getElementById("status").innerText="Joined room: "+room
 document.getElementById("game").style.display="block"

 db.ref("rooms/"+room+"/players/"+playerId).set(true)

 db.ref("rooms/"+room+"/pile").on("value",snap=>{
   pile=snap.val()||[]
   updatePile()
 })

 db.ref("rooms/"+room+"/plays").on("child_added",snap=>{
   const data=snap.val()
   if(data.player!==playerId){
      pile.push(...data.cards)
      updatePile()
   }
 })

 if(Math.random()<0.5) startHand()
}

function startHand(){
 const deck=createDeck()
 shuffle(deck)
 hand=deck.slice(0,7)
 renderHand()
}

function createDeck(){
 const suits=['♠','♥','♦','♣']
 const deck=[]
 for(let s of suits){
 for(let v=1;v<=13;v++) deck.push(v+s)
 }
 return deck
}

function shuffle(a){
 for(let i=a.length-1;i>0;i--){
 const j=Math.floor(Math.random()*(i+1))
 ;[a[i],a[j]]=[a[j],a[i]]
 }
}

function renderHand(){
 const div=document.getElementById("hand")
 div.innerHTML=""
 hand.forEach((c,i)=>{
 const el=document.createElement("span")
 el.className="card"
 el.innerText=c
 el.onclick=()=>selectCard(i)
 div.appendChild(el)
 })
}

let selected=null
function selectCard(i){selected=i}

function playCard(){
 if(selected===null) return
 const card=hand.splice(selected,1)

 db.ref("rooms/"+room+"/plays").push({
   player:playerId,
   cards:card
 })

 pile.push(...card)
 updatePile()
 renderHand()
 selected=null
}

function callBS(){
 alert("Bullshit called! (Add your own rule check)")
}

function updatePile(){
 document.getElementById("pile").innerText=pile.length
 db.ref("rooms/"+room+"/pile").set(pile)
}

</script>

</body>
</html>
