<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Christmas-Themed Advent — December 2025</title>
<style>
  body{margin:0; font-family:system-ui,-apple-system,'Segoe UI',Roboto,'Helvetica Neue',Arial; background:#f4f0e8 url('https://i.imgur.com/YOUR_WALL_BACKGROUND.jpg') center top / cover no-repeat; position:relative; overflow-x:hidden;}
  header{text-align:center; padding:28px; color:#b3002d; text-shadow:1px 1px 2px #fff;}
  h1{margin:0;font-size:32px;}
  .stage{display:flex;gap:24px;justify-content:center; flex-wrap:wrap; padding:20px; position:relative; z-index:1;}
  .stack{width:280px; position:relative}
  .page{background:#fff url('') center/contain no-repeat; padding:16px; border-radius:12px; box-shadow:0 8px 20px rgba(0,0,0,0.15); border:2px solid #e3d9d0; cursor:pointer; transform-origin:50% 0%; min-height:180px; display:flex; flex-direction:column; justify-content:flex-end; background-size:cover; color:#222;}
  .page h2{margin:0;font-size:18px;color:#b3002d; text-shadow:1px 1px 2px #fff;}
  .page .task{margin-top:10px; line-height:1.4; background:rgba(255,255,255,0.85); padding:6px 8px; border-radius:6px;}
  .page .small{font-size:12px;color:#555; margin-top:6px;}
  .fallen{transform:rotate(90deg) translateY(20px) translateX(40px) !important; opacity:0; transition:transform 700ms ease, opacity 700ms ease;}
  .removed{display:none}
  .today-badge{position:absolute; top:10px; right:10px; background:#b3002d; color:#fff; padding:4px 8px; border-radius:10px; font-weight:600; font-size:12px;}
  /* Twinkling lights animation */
  .lights{position:absolute; top:0; left:0; width:100%; height:100%; pointer-events:none; z-index:0;}
  .light{position:absolute; width:6px; height:6px; border-radius:50%; background:#fff; opacity:0; box-shadow:0 0 8px rgba(255,255,255,0.8); animation:twinkle 2s infinite ease-in-out;}
  @keyframes twinkle{0%,100%{opacity:0.2;}50%{opacity:1;}}
</style>
</head>
<body>
<div class="lights" id="lights"></div>
<header>
  <h1>Christmas-Themed Advent — December 2025</h1>
  <p>Click today's page to tear it off and reveal your festive task!</p>
</header>
<main>
<section class="stage" id="stage">
  <div class="stack" id="stack"></div>
</section>
</main>
<script>
const startYear=2025,startMonth=11;
const baseTasks=[
  {id:'highest_daily_interactions', title:'Highest Daily Interactions', fluff:[
    'Celebrate the teammate who handled the highest number of interactions today. Share a highlight and a virtual candy cane!',
    'Shoutout to today\'s interaction champion! Spread holiday cheer with a festive emoji.'
  ]},
  {id:'highest_daily_closed_unique', title:'Highest Daily Closed (Unique)', fluff:[
    'Recognize the top closer today and post one tip they used to keep their queue clean.',
    'Award the person who closed the most unique conversations — let\'s sprinkle some festive confetti in Slack!'
  ]},
  {id:'most_positive_csat', title:'Most Positive CSAT (Month‑to‑Date)', fluff:[
    'Spotlight who has earned the most positive CSATs so far this month with a digital holly crown.',
    'Lead applause for the teammate with best month‑to‑date CSAT. Add a Christmas GIF to celebrate!'
  ]},
  {id:'most_tp_month_to_date', title:'Most TP (Month‑to‑Date)', fluff:[
    'Recognise the team member with the most TP this month. Offer them a festive reward or bonus break.',
    'TP leaderboard leader — have them choose a quick holiday challenge for the team.'
  ]},
  {id:'song_conga', title:'Song Conga', fluff:[
    'Add your favorite Christmas song to the team conga line — Supers will vote for the best tune!'
  ]},
  {id:'slack_emoji', title:'Slack Emoji Contest', fluff:[
    'Design or add a Christmas emoji to Slack. Seniors will vote for the best one!'
  ]},
  {id:'empty_followups_friday', title:'Friday — Empty Follow‑Up Queues Points', fluff:[
    'It\'s Friday! Award points to everyone with empty follow‑up queues and celebrate tidy workflows!'
  ]}
];
const dec18={
  title:'December 18 — Festive Outfit Competition',
  parts:[
    'Dress up: Most festive outfit on the team meeting — Supers will judge and crown the winner.'
  ]
};
const christmasImages=[
  'https://i.imgur.com/TreeLights.png',
  'https://i.imgur.com/PolarBearScarf.png',
  'https://i.imgur.com/PresentsPile.png',
  'https://i.imgur.com/PenguinSnowflakes.png',
  'https://i.imgur.com/SantaSleigh.png',
  'https://i.imgur.com/HotChocolate.png',
  'https://i.imgur.com/YuleLog.png',
  'https://i.imgur.com/GingerbreadHouse.png',
  'https://i.imgur.com/SnowmanHouse.png',
  'https://i.imgur.com/Rudolf.png'
];
function makeSeededRng(seed){function xmur3(str){var h=1779033703^str.length;for(var i=0;i<str.length;i++){h=Math.imul(h^str.charCodeAt(i),3432918353);h=h<<13|h>>>19;}return function(){h=Math.imul(h^(h>>>16),2246822507);h=Math.imul(h^(h>>>13),3266489909);return (h^=h>>>16)>>>0;}}function mulberry32(a){return function(){var t=(a+=0x6D2B79F5);t=Math.imul(t^t>>>15,t|1);t^=t+Math.imul(t^t>>>7,t|61);return ((t^t>>>14)>>>0)/4294967296;}}var h=xmur3(seed);return mulberry32(h());}
function generateCalendar(){
  const stack=document.getElementById('stack');stack.innerHTML='';
  const now=new Date();
  const year=startYear;const monthIndex=startMonth;
  const days=[];
  for(let d=1;d<=31;d++){days.push({date:new Date(year,monthIndex,d),day:d});}
  const isNoTask=dt=>{const w=dt.getDay();return w===0||w===6||dt.getDate()===25||dt.getDate()===26;};
  for(let i=days.length-1;i>=0;i--){
    const day=days[i];const dt=day.date;const page=document.createElement('div');page.className='page';page.setAttribute('data-day',dt.getDate());
    const h=document.createElement('h2');h.textContent=dt.getDate()+' Dec';page.appendChild(h);
    const taskDiv=document.createElement('div');taskDiv.className='task';
    if(isNoTask(dt)){taskDiv.innerHTML='<em>No task — weekend / holiday</em>'; page.style.opacity='0.7';}
    else if(dt.getDate()===18){taskDiv.innerHTML=dec18.parts.map(p=>`<div>${p}</div>`).join('');}
    else{
      const dSeed='Dec2025-'+dt.getDate();const rng=makeSeededRng(dSeed);
      let taskPool=baseTasks.filter(t=>t.id!=='empty_followups_friday');
      if(dt.getDay()===5)taskPool=baseTasks.filter(t=>t.id==='empty_followups_friday');
      const choiceIndex=Math.floor(rng()*taskPool.length);
      const task=taskPool[choiceIndex];
      const variant=task.fluff[Math.floor(rng()*task.fluff.length)];
      taskDiv.innerHTML=`<div><strong>${task.title}:</strong> ${variant}</div>`;
    }
    page.appendChild(taskDiv);
    const small=document.createElement('div');small.className='small';small.textContent='Click to tear this page off';page.appendChild(small);
    const imgIdx=Math.floor(Math.random()*christmasImages.length); page.style.backgroundImage=`url('${christmasImages[imgIdx]}')`;
    page.addEventListener('click',()=>{page.classList.add('fallen');setTimeout(()=>{page.classList.add('removed');},750);});
    const offset=(31-dt.getDate())*6; page.style.position='relative'; page.style.zIndex=2000-dt.getDate(); page.style.top=offset+'px';
    stack.appendChild(page);
  }
}

function createTwinklingLights(){
  const container=document.getElementById('lights');
  for(let i=0;i<50;i++){
    const light=document.createElement('div');light.className='light';
    light.style.top=Math.random()*100+'%';
    light.style.left=Math.random()*100+'%';
    light.style.animationDuration=(1+Math.random()*2)+'s';
    light.style.background=['#fff','#ffd700','#ff69b4','#00ffff'][Math.floor(Math.random()*4)];
    container.appendChild(light);
  }
}

createTwinklingLights();
generateCalendar();
</script>
</body>
</html>
