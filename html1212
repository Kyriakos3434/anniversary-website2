<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Welcome to Our Anniversary 💖</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
    body { min-height: 100vh; background: radial-gradient(circle at top, #2b0a3d, #120018); color: #ffb3ec; overflow-x: hidden; overflow-y: auto; position: relative; }
    .glow { color: #ff7ad9; text-shadow: 0 0 5px #ff7ad9, 0 0 10px #ff4fcf, 0 0 20px #ff2fc3, 0 0 40px rgba(255, 47, 195, 0.7); }
    header { padding: 80px 20px 60px; text-align: center; }
    header h1 { font-size: clamp(2.5rem, 5vw, 4rem); margin-bottom: 10px; }
    header p { font-size: 1.2rem; opacity: 0.9; }
    .paper { width: 100%; display: flex; justify-content: center; padding-bottom: 120px; flex-direction: column; align-items: center; }
    .love-box { width: min(900px, 90%); background: rgba(40, 5, 70, 0.65); border: 2px solid #ff7ad9; border-radius: 20px; padding: 60px 40px; box-shadow: 0 0 15px rgba(255, 122, 217, 0.6), inset 0 0 20px rgba(255, 122, 217, 0.2); position: relative; z-index: 1; }
    .section { margin-bottom: 80px; text-align: center; }
    .section h2 { font-size: 2.2rem; margin-bottom: 20px; }
    .section p { font-size: 1.1rem; line-height: 1.9; max-width: 700px; margin: 0 auto; color: #ffd6f3; }
    .countdowns { display: flex; flex-direction: column; gap: 30px; margin-top: 40px; }
    .countdown-box { background: #000; padding: 20px 25px; border-radius: 15px; font-size: 1.2rem; text-align: center; box-shadow: 0 0 20px rgba(255, 122, 217, 0.6); }
    .countdown-box span { display: block; margin-top: 10px; font-size: 2.4rem; font-weight: bold; }
    .questions { display: flex; flex-direction: column; gap: 40px; margin-top: 40px; }
    .question textarea { width: 100%; min-height: 100px; background: #000; border: 2px solid #ff7ad9; border-radius: 12px; padding: 15px; color: #ffb3ec; font-size: 1rem; box-shadow: 0 0 15px rgba(255, 122, 217, 0.5); margin-top: 10px; }
    .love-range { width: 100%; margin-top: 15px; accent-color: #ff2fc3; filter: drop-shadow(0 0 6px #ff2fc3); }
    .range-value { margin-top: 10px; font-size: 1.6rem; }
    .buttons { margin-top: 15px; display: flex; gap: 15px; justify-content: center; }
    .buttons button { background: #000; border: 2px solid #ff7ad9; color: #ff7ad9; padding: 8px 18px; border-radius: 10px; cursor: pointer; box-shadow: 0 0 10px rgba(255, 122, 217, 0.6); }
    .star { position: fixed; top: 0; width: 4px; height: 4px; background: #ff7ad9; border-radius: 50%; opacity: 0.8; pointer-events: none; animation: fall linear infinite; }
    @keyframes fall { 0% { transform: translateY(-10px) scale(0.5); opacity:0.8; } 100% { transform: translateY(110vh) scale(1); opacity:0; } }
    .tap-heart-box { width: min(900px, 90%); background: rgba(40, 5, 70, 0.65); border: 2px solid #ff7ad9; border-radius: 20px; padding: 40px; margin: 50px 0; text-align: center; box-shadow: 0 0 15px rgba(255, 122, 217, 0.6), inset 0 0 20px rgba(255, 122, 217, 0.2); }
    .heart-button { font-size: 3rem; cursor: pointer; background: none; border: none; color: #ff7ad9; text-shadow: 0 0 5px #ff7ad9, 0 0 10px #ff2fc3; }
    .heart-count { font-size: 2rem; margin-top: 10px; color: #ffb3ec; text-shadow: 0 0 5px #ff7ad9; }
    .notes-box { width: min(900px, 90%); border: 2px solid #ff7ad9; border-radius: 20px; padding: 40px; margin: 50px 0; box-shadow: 0 0 15px rgba(255, 122, 217, 0.6); color: #ffb3ec; display: flex; flex-direction: column; align-items: center; }
    .notes-box h2 { font-size: 2.5rem; font-weight: bold; margin-bottom: 20px; }
    .notes-box textarea { width: 100%; min-height: 150px; background: #000; border: 2px solid #ff7ad9; border-radius: 12px; padding: 15px; color: #ffb3ec; font-size: 1rem; margin-bottom: 15px; }
    .notes-list { margin-top: 20px; text-align: left; width: 100%; }
    .notes-list p { margin-bottom: 10px; }
  </style>
</head>
<body>
  <header>
    <h1 class="glow">Welcome to Our Anniversary 💖</h1>
    <p class="glow" style="margin-top:20px; font-size:1.1rem; max-width:700px; margin-left:auto; margin-right:auto; line-height:1.8;">Hey Princess, this is Kyriakos. I made this website for you so you can remember every part of our relationship, every feeling we’ve shared, and every moment that shaped who we are together. 💖</p>
  </header>
  <main class="paper">
    <div class="love-box" style="min-height:1200px;">
      <section class="section">
        <h2 class="glow">Important Dates Countdowns 💗</h2>
        <div class="countdowns">
          <div class="countdown-box glow" id="anniversary">Anniversary Date (16 of every month): <span></span></div>
          <div class="countdown-box glow" id="birthday">Your Birthday (23/09 of every year): <span></span></div>
          <div class="countdown-box glow" id="name-irini">Name's Day Ειρήνη (05/05 every year): <span></span></div>
          <div class="countdown-box glow" id="name-nefeli">Name's Day Νεφέλη (06/08 every year): <span></span></div>
        </div>
      </section>
      <section class="section">
        <h2 class="glow">Questions About Me 💗</h2>
        <div class="questions">
          <div class="question">
            <p class="glow">1) How would you describe me as a person in 5 words?</p>
            <textarea></textarea>
            <div class="buttons"><button>Done</button><button>Reset</button></div>
          </div>
          <div class="question">
            <p class="glow">2) What promise would you want us to keep no matter what?</p>
            <textarea></textarea>
            <div class="buttons"><button>Done</button><button>Reset</button></div>
          </div>
          <div class="question">
            <p class="glow">3) If we wrote a book about our love, what would be the title?</p>
            <textarea></textarea>
            <div class="buttons"><button>Done</button><button>Reset</button></div>
          </div>
          <div class="question">
            <p class="glow">4) Do you want me to change something about myself?</p>
            <textarea></textarea>
            <div class="buttons"><button>Done</button><button>Reset</button></div>
          </div>
          <div class="question">
            <p class="glow">5) How has being with me changed you?</p>
            <textarea></textarea>
            <div class="buttons"><button>Done</button><button>Reset</button></div>
          </div>
          <div class="question">
            <p class="glow">6) How much do we love each other?</p>
            <input type="range" min="0" max="100" value="50" class="love-range">
            <div class="range-value glow">50%</div>
            <div class="buttons"><button>Done</button><button>Reset</button></div>
          </div>
        </div>
      </section>
      <div class="tap-heart-box">
        <h2 class="glow">Press to Increase ❤️</h2>
        <button class="heart-button">❤️</button>
        <div class="heart-count">0</div>
      </div>
      <div class="notes-box">
        <h2 class="glow">Notes About Future 📝</h2>
        <textarea id="note-input" placeholder="Type your note here..."></textarea>
        <div class="buttons">
          <button id="note-done">Done</button><button id="note-reset">Reset</button>
        </div>
        <div class="notes-list" id="notes-list"></div>
      </div>
      <div class="section">
        <h2 class="glow">Let’s Sit Down and Listen ❤️</h2>
        <div class="notes-box" id="envelope" style="cursor:pointer;">
          <p style="font-size:1.1rem; opacity:0.9;">📩 Tap the envelope to open</p>
          <div id="letter" style="margin-top:25px; color:#ffd36a; text-shadow:0 0 6px #ffd36a, 0 0 12px #ffcc55; font-size:1.15rem; line-height:1.9; display:none;"></div>
        </div>
      </div>
      <div style="min-height:900px;"></div>
    </div>
  </main>
  <script>
    function updateCountdowns(){
      const now = new Date();
      const year = now.getFullYear();
      function daysRemaining(month, day){
        let target = new Date(year, month-1, day);
        if(target < now) target.setFullYear(year+1);
        return Math.ceil((target-now)/(1000*60*60*24));
      }
      document.querySelector('#anniversary span').textContent = daysRemaining(new Date().getMonth()+1,16)+' days remaining';
      document.querySelector('#birthday span').textContent = daysRemaining(9,23)+' days remaining';
      document.querySelector('#name-irini span').textContent = daysRemaining(5,5)+' days remaining';
      document.querySelector('#name-nefeli span').textContent = daysRemaining(8,6)+' days remaining';
    }
    setInterval(updateCountdowns,1000*60*60); updateCountdowns();
    const heartButton=document.querySelector('.tap-heart-box .heart-button');
    const heartCountDisplay=document.querySelector('.tap-heart-box .heart-count');
    let heartCount=0;
    heartButton.addEventListener('click',()=>{heartCount++; heartCountDisplay.textContent=heartCount;});
    let noteCounter=1;
    const noteInput=document.getElementById('note-input');
    const noteDone=document.getElementById('note-done');
    const noteReset=document.getElementById('note-reset');
    const notesList=document.getElementById('notes-list');
    noteDone.addEventListener('click',()=>{const text=noteInput.value.trim(); if(text!==''){const p=document.createElement('p'); p.textContent=`Note ${noteCounter}): ${text}`; notesList.appendChild(p); noteCounter++; noteInput.value='';}});
    noteReset.addEventListener('click',()=>{const notes=notesList.querySelectorAll('p'); if(notes.length>0){notesList.removeChild(notes[notes.length-1]);}});
    const envelope=document.getElementById('envelope');
    const letter=document.getElementById('letter');
    const message=`Hey Princess, I made this website to show you how deeply and genuinely I love you but not only for that. This space exists to remind you of our moments, our memories, and every special occasion that shapes our life together. I want you to always remember that I would do absolutely anything to see my princess happy and smiling, because making you feel loved is my purpose. I love you more than words can explain, and I will never stop reminding you that you are my favorite person in this world. I am so grateful that I chose you, my girlfriend, my partner, and the woman I truly want as my wife, because I want us to last forever. Even if forever feels impossible sometimes, I promise you that I will never get tired of you, and I will always choose us. I want to give you the love that the world never gave me, because you deserve it completely. Never feel like you need to hide who you are or stop doing the things you love, I would never limit you, only support you. I love you to the moon and back, endlessly.

(All written and created by me)

Your man, your husband, and your boyfriend Kyriakos.
LOVE YOU!
14/12/2025.`;
    let revealed=false;
    envelope.addEventListener('click',()=>{if(revealed)return; revealed=true; letter.style.display='block'; letter.textContent=''; const words=message.split(' '); let i=0; const interval=setInterval(()=>{letter.textContent+=words[i]+' '; i++; if(i>=words.length)clearInterval(interval);},120);});
  </script>
</body>
</html>
