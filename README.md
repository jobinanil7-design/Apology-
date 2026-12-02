
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For My Ishiiii 💗</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  font-family: Georgia, serif;
  background: linear-gradient(135deg, #ffe1ed, #f5e5ff, #fff0f5);
  color: #80536f;
  text-align: center;
  overflow-x: hidden;
}

.container {
  width: 90%;
  max-width: 520px;
  margin: 55px auto;
  padding: 30px 23px;
  background: rgba(255,255,255,0.85);
  border-radius: 28px;
  box-shadow: 0 12px 40px #c98ba944;
  position: relative;
  z-index: 2;
}

h1 {
  color: #c66e99;
  font-size: 37px;
}

h2 {
  color: #bd7598;
}

p {
  font-size: 17px;
  line-height: 1.8;
}

.heart {
  font-size: 65px;
  animation: heartbeat 1.3s infinite;
}

@keyframes heartbeat {
  0%,100% { transform: scale(1); }
  50% { transform: scale(1.2); }
}

button {
  background: linear-gradient(120deg,#e99cbd,#c69de0);
  color: white;
  border: none;
  padding: 14px 23px;
  border-radius: 30px;
  font-size: 16px;
  margin: 12px 5px;
  cursor: pointer;
}

button:active {
  transform: scale(.95);
}

.section {
  display: none;
  margin-top: 25px;
  padding: 20px;
  border-radius: 20px;
  background: #fff0f6;
  animation: appear .7s ease;
}

@keyframes appear {
  from { opacity: 0; transform: translateY(15px); }
  to { opacity: 1; transform: translateY(0); }
}

.envelope {
  font-size: 75px;
  cursor: pointer;
  transition: .4s;
}

.envelope:hover {
  transform: scale(1.1);
}

.float {
  position: fixed;
  top: -30px;
  animation: fall 12s linear infinite;
  pointer-events: none;
  opacity: .6;
  z-index: 1;
}

@keyframes fall {
  to { transform: translateY(110vh) rotate(360deg); }
}

.final {
  color: #c36e96;
  font-size: 23px;
  font-weight: bold;
}

</style>
</head>

<body>

<div class="float" style="left:10%">💗</div>
<div class="float" style="left:30%;animation-delay:3s">♡</div>
<div class="float" style="left:70%;animation-delay:5s">🌸</div>
<div class="float" style="left:90%;animation-delay:2s">💗</div>

<div class="container">

<div id="home">
  <p>♡ A LITTLE SOMETHING FROM MY HEART in which ur only there♡</p>

  <div class="heart">💗</div>

  <h1>For My Ishiiii and ishhhhhh</h1>

  <h2>A little piece of my heart...</h2>

  <p>
    I am sorry yaar i don't want to hurt you but 
    i really want to express jb aap mujhse ruth jate ho toh how i feel....
  </p>

  <p>Will you open something for me? 🥺</p>

  <div class="envelope" onclick="openLetter()">💌</div>

  <button onclick="openLetter()">
    Open your letter ♡
  </button>
</div>


<div id="letter" class="section">

  <h1>I'm Sorry, Ishiiii 🥺</h1>

  <p>Heyyyyy Ishiiii,</p>

  <p>
    First of all, I'm genuinely sorry.
    I know sometimes mai mazak aur joke krne mai bhtt hadd parketa hu
    pr kbhi bhi hurt krna mera intention nhi raha hai,
    and you dont know tm aise chup ho jati ho toh kya hota h mera
    kyuki u r that person jiske pass mai jata hu apne happy se leke sad
    time nai......
    I should understand ki ek point ke baad jyada hojta h.
  </p>

  <p>
    I wish I could explain how special you
    are to me. You are not just some random
    person who entered my life.
    You have become someone I genuinely
    treasure.
    really jb tm mere se baat krna bnd krdi thi na phli baar
    toh tnhe pta h nai qawali sunta tha....aur sbse jyada maine on loop sunta tha 
    ki NFAK ka rabba lakh lakh shukr manawa ki kade mera yaar mil jaye
    ohde pairan di mai dhul bn jawa ke jadoon mera yaar mil jaye🥺❤️
  </p>

  <button onclick="showSection('heartSection')">
    There's something else... 💗
  </button>

</div>


<div id="heartSection" class="section">

  <h2>Your place in my heart ♡</h2>

  <p>
    Do you know what makes someone special?
    Sometimes it's not grand gestures or
    extraordinary memories.
  </p>

  <p>
    tnhare sath time spend krna ghumna baat 
    hasne ,lame joke pe hansa bin matlb ke baaton pr
    hasna itna acvha lgta h na ishiii.
    tmhare sath naya naya chiz explore krna game khelna wo sarak wala
    cycle pe baitha ke ghumana sbse best chiz h isha🥺...aur kayi sara
    chiz h jo maine tmhare sath hi sikha ayr try kiya
  </p>

  <p>
    And Ishiiii, you are that person
    for me.
  </p>

  <p>
    I'm genuinely thanful and always pray to god ki woh tmko bheje life mai
    ek accha dost ek acchi insaan jo itna krti h bin soche jo ek baar 
    bhi nhi sochti hai turant madad krne aati ho🥺
  </p>

  <button onclick="showSection('promise')">
    One little promise 🤍
  </button>

</div>


<div id="promise" class="section">

  <h2>I want you to know...</h2>

  <p>
    I don't want my sorry to be just
    beautiful words on a screen.
  </p>

  <p>
    I want to understand you better.
    I want to listen instead of assuming.
    I want to respect your feelings
    and be more careful with your heart.
  </p>

  <p>
    I know itni baar sorry bolke wahi kam krdiya hai
    ki kya bolun khud mai sharam aati hai please isha 
    maaf krdena 🥺
  </p>

  <button onclick="showSection('hug')">
    Now, a little surprise 🫂
  </button>

</div>


<div id="hug" class="section">

  <h1>COME HEREEE 🫂</h1>

  <div class="heart">🤗</div>

  <p>
    Imagine the warmest, longest,
    gentlest hug ever🥺🫂.
  </p>

  <p>
    Just a warm hug with no air in between .
  </p>

  <button onclick="showSection('final')">
    One last thing, Ishiiii... 💌
  </button>

</div>


<div id="final" class="section">

  <h2>For my favourite human ♡</h2>

  <p>
    Thank you for your existence.
    Thank you for your kindness,
    your care, your laughter and
    all the little moments.
  </p>

  <p>
    I hope life gives you all the happiness
    your heart deserves.
  </p>

  <p class="final">
    You are precious, Ishiiii. ❤️
  </p>

  <p>
    Lots and lots of warmth,
    lots of hugs and a little extra love.
  </p>

  <div class="heart">💗</div>

  <h2>I'm really grateful for you.</h2>

  <p>Always take care of yourself, okayyy?</p>

  <p>— Someone who cares about you ♡</p>

  <button onclick="location.reload()">
    Read it again ↻
  </button>

</div>

</div>

<script>

function openLetter() {
  document.getElementById("home").style.display = "none";
  document.getElementById("letter").style.display = "block";
  window.scrollTo({top:0,behavior:"smooth"});
}

function showSection(id) {

  document.querySelectorAll(".section").forEach(section => {
    section.style.display = "none";
  });

  document.getElementById(id).style.display = "block";

  window.scrollTo({top:0,behavior:"smooth"});
}

</script>

</body>
</html>



