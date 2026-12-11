# master-and-apprentice-try
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>养徒记 · 翠微</title>
<style>
  :root{
    --bg1:#e9f5ee;
    --bg2:#e4f1f8;
    --panel:rgba(255,255,255,.78);
    --line:#cbe4d8;
    --text:#2d4a42;
    --muted:#7a9a90;
    --accent:#4aa890;
    --accent2:#5b9fd4;
    --favor:#e88aab;
    --trust:#5fa8d3;
    --safety:#5fb573;
    --mood:#dfa93a;
    --martial:#a48fd0;
    --health:#e08263;
  }
  *{box-sizing:border-box;}
  html,body{height:100%;}
  body{
    margin:0;
    background:linear-gradient(160deg,#e9f5ee 0%,#eaf3f9 55%,#e4f1f8 100%);
    background-attachment:fixed;
    color:var(--text);
    font-family:"Songti SC","STSong","SimSun","Noto Serif SC",serif;
    font-size:15px;
    line-height:1.7;
    padding:18px 12px 60px;
  }
  .app{max-width:880px;margin:0 auto;}

  header{text-align:center;margin-bottom:18px;}
  header h1{
    margin:0;
    font-size:26px;
    letter-spacing:.35em;
    font-weight:600;
    background:linear-gradient(90deg,#3f9e85,#4f9bd6);
    -webkit-background-clip:text;
    background-clip:text;
    color:transparent;
  }
  header .sub{color:var(--muted);font-size:12.5px;letter-spacing:.15em;margin-top:6px;}

  .hud{
    display:flex;flex-wrap:wrap;gap:8px;
    background:var(--panel);border:1px solid var(--line);
    border-radius:14px;padding:10px 12px;margin-bottom:14px;
    box-shadow:0 3px 14px rgba(90,160,140,.08);
  }
  .hud-item{
    flex:1 1 120px;display:flex;flex-direction:column;
    padding:4px 8px;border-left:2px solid rgba(74,168,144,.35);
  }
  .hud-item .k{font-size:11px;color:var(--muted);letter-spacing:.18em;}
  .hud-item .v{font-size:14.5px;color:#2f8a74;font-weight:600;}

  .panel{
    background:var(--panel);border:1px solid var(--line);
    border-radius:14px;padding:14px 16px;margin-bottom:14px;
    box-shadow:0 3px 14px rgba(90,160,140,.08);
  }
  .panel-title{
    font-size:13px;font-weight:600;letter-spacing:.22em;
    color:#3f9e85;margin:0 0 10px;padding-left:9px;
    border-left:3px solid var(--accent);
  }
  .panel-title small{color:var(--muted);font-weight:400;letter-spacing:.1em;margin-left:6px;font-size:11px;}

  /* 属性 */
  .attrs{display:grid;grid-template-columns:repeat(2,1fr);gap:12px 22px;}
  .attr-head{display:flex;justify-content:space-between;align-items:baseline;font-size:13px;}
  .attr-name{color:var(--muted);letter-spacing:.1em;}
  .attr-val{font-weight:700;font-family:"Consolas",monospace;font-size:14px;}
  .bar{
    position:relative;height:8px;border-radius:6px;
    background:#e8f1ec;border:1px solid #d5e6de;margin-top:5px;overflow:hidden;
  }
  .bar::after{
    content:'';position:absolute;left:50%;top:0;bottom:0;width:1px;
    background:#c5dcd2;
  }
  .fill{
    position:absolute;top:0;bottom:0;left:50%;width:0;
    border-radius:4px;transition:width .35s ease,left .35s ease,background .35s ease;
  }

  /* 行动 */
  .actions{display:grid;grid-template-columns:repeat(auto-fit,minmax(140px,1fr));gap:10px;margin-bottom:16px;}
  .act-btn{
    display:flex;flex-direction:column;gap:5px;align-items:center;
    background:#ffffff;border:1px solid var(--line);
    border-radius:10px;padding:12px 12px;cursor:pointer;text-align:center;
    color:var(--text);font-family:inherit;font-size:14px;
    transition:.18s;
  }
  .act-btn:hover:not(:disabled){
    border-color:var(--accent);background:#f0faf5;
    transform:translateY(-1px);box-shadow:0 4px 14px rgba(74,168,144,.16);
  }
  .act-btn:disabled{opacity:.35;cursor:not-allowed;}
  .act-name{font-size:15px;font-weight:600;color:#3f9e85;letter-spacing:.14em;}

  .item-btn{
    background:linear-gradient(180deg,#eaf7f0,#ddf0e6);
    border-color:#8fc9b4;
  }
  .item-btn .act-name{color:#2f8a74;}

  .end-month{
    display:block;width:100%;padding:12px;margin-top:4px;
    background:linear-gradient(180deg,#ddf2e8,#cae8da);
    border:1px solid var(--accent);border-radius:10px;
    color:#2f6b5b;font-family:inherit;font-size:15px;
    letter-spacing:.3em;cursor:pointer;transition:.2s;
  }
  .end-month:hover{background:linear-gradient(180deg,#d0efe0,#bce3d2);box-shadow:0 0 20px rgba(74,168,144,.22);}
  .end-month:disabled{opacity:.35;cursor:not-allowed;}

  /* 成就 */
  .achieve-list{display:flex;flex-wrap:wrap;gap:8px;}
  .achieve-tag{
    display:inline-flex;align-items:center;gap:6px;
    font-size:12.5px;color:#8a6d2a;
    background:linear-gradient(180deg,#fdf5e2,#f5ead0);
    border:1px solid #e3cb96;border-radius:20px;
    padding:4px 14px;letter-spacing:.05em;
    box-shadow:0 2px 8px rgba(200,170,90,.15);
  }
  .achieve-tag .ico{font-size:14px;}

  /* 日志 */
  .log{height:190px;overflow-y:auto;font-size:13px;padding-right:6px;}
  .log::-webkit-scrollbar{width:6px;}
  .log::-webkit-scrollbar-thumb{background:#c5dcd2;border-radius:3px;}
  .log-item{padding:4px 0;border-bottom:1px dashed rgba(203,228,216,.8);animation:fadeIn .3s;}
  .log-item.sys{color:#3f9e85;text-align:center;letter-spacing:.15em;font-size:12.5px;}
  .log-item.event{color:#4f8fc0;}
  .log-item.item{color:#b08030;}
  .log-item.achieve{color:#b08030;font-weight:600;}
  @keyframes fadeIn{from{opacity:0;transform:translateY(-3px);}to{opacity:1;transform:none;}}

  /* 遮罩层 */
  .overlay{
    position:fixed;inset:0;z-index:50;
    background:rgba(228,243,238,.82);backdrop-filter:blur(5px);
    display:flex;align-items:center;justify-content:center;padding:20px;
  }
  .overlay.hidden{display:none;}

  .card{
    max-width:560px;width:100%;
    background:linear-gradient(180deg,#ffffff,#f4faf8);
    border:1px solid var(--accent);border-radius:16px;
    padding:26px 28px;box-shadow:0 18px 50px rgba(74,168,144,.22);
    animation:pop .35s ease;
  }
  @keyframes pop{from{opacity:0;transform:scale(.94) translateY(10px);}to{opacity:1;transform:none;}}

  .card h2{
    margin:0 0 14px;font-size:22px;color:#3f9e85;
    letter-spacing:.25em;text-align:center;
  }
  .card p{color:#4a6b62;font-size:14px;margin:0 0 14px;text-indent:2em;}
  .card .center{text-align:center;text-indent:0;}

  .btn-main{
    display:block;width:100%;margin-top:18px;padding:13px;
    background:linear-gradient(180deg,#d8f0e5,#c2e5d5);
    border:1px solid var(--accent);border-radius:10px;
    color:#2f6b5b;font-family:inherit;font-size:16px;
    letter-spacing:.3em;cursor:pointer;transition:.2s;
  }
  .btn-main:hover{background:linear-gradient(180deg,#c9ebdd,#b0ddca);box-shadow:0 0 24px rgba(74,168,144,.28);}

  .opt-btn{
    display:block;width:100%;margin:10px 0;padding:12px 16px;text-align:left;
    background:#ffffff;border:1px solid var(--line);border-radius:10px;
    color:var(--text);font-family:inherit;font-size:14px;cursor:pointer;transition:.18s;
  }
  .opt-btn:hover{border-color:var(--accent);background:#f0faf5;}
  .opt-btn .opt-label{color:#3f9e85;font-weight:600;margin-right:8px;}
  .opt-btn .opt-eff{display:block;font-size:11.5px;color:var(--muted);margin-top:4px;}

  .event-tag{
    display:inline-block;font-size:11px;letter-spacing:.3em;
    color:#4f8fc0;border:1px solid #a8cde8;border-radius:20px;
    padding:2px 12px;margin-bottom:12px;
  }

  #end-tag{
    display:block;text-align:center;font-size:12px;
    letter-spacing:.4em;margin-bottom:6px;
  }
  .end-attrs{
    display:grid;grid-template-columns:repeat(3,1fr);gap:8px;
    margin:18px 0 4px;padding-top:14px;border-top:1px solid var(--line);
    font-size:12.5px;color:var(--muted);text-align:center;
  }
  .end-attrs b{font-family:"Consolas",monospace;font-size:15px;}

  .end-achieve{
    margin-top:16px;padding-top:12px;border-top:1px dashed var(--line);
    font-size:12.5px;color:#8a6d2a;text-align:center;
  }

  @media (max-width:560px){
    .attrs{grid-template-columns:1fr;}
    .actions{grid-template-columns:repeat(2,1fr);}
    header h1{font-size:22px;}
    .end-attrs{grid-template-columns:repeat(2,1fr);}
  }
</style>
</head>
<body>

<div class="app">
  <header>
    <h1>养徒记</h1>
    <div class="sub">你是翠柳 · 你的徒弟叫翠微</div>
  </header>

  <section class="hud">
    <div class="hud-item"><span class="k">时间</span><span class="v" id="hud-time">第 1 年 正月</span></div>
    <div class="hud-item"><span class="k">体力</span><span class="v" id="hud-stamina">5 / 5</span></div>
    <div class="hud-item"><span class="k">行动点</span><span class="v" id="hud-ap">2 / 2</span></div>
    <div class="hud-item"><span class="k">行囊</span><span class="v" id="hud-items">空</span></div>
    <div class="hud-item"><span class="k">剩余光阴</span><span class="v" id="hud-left">84 个月</span></div>
  </section>

  <section class="panel">
    <div class="attrs" id="attrs"></div>
  </section>

  <section class="panel">
    <h2 class="panel-title">日常行动 <small>每次消耗 1 体力 · 月末有自然衰减</small></h2>
    <div class="actions" id="daily-actions"></div>

    <h2 class="panel-title">特殊行动 <small>每次消耗 1 行动点 · 每月 1 点，正月 2 点</small></h2>
    <div class="actions" id="special-actions"></div>

    <div id="item-actions-wrap" style="display:none;">
      <h2 class="panel-title">行囊道具 <small>使用不消耗行动</small></h2>
      <div class="actions" id="item-actions"></div>
    </div>

    <button class="end-month" id="end-month">结束本月 →</button>
  </section>

  <section class="panel" id="achieve-panel" style="display:none;">
    <h2 class="panel-title">成 就</h2>
    <div class="achieve-list" id="achieve-list"></div>
  </section>

  <section class="panel">
    <h2 class="panel-title">记事</h2>
    <div class="log" id="log"></div>
  </section>
</div>

<!-- 开场 -->
<div class="overlay" id="intro">
  <div class="card">
    <h2>缘 起</h2>
    <p>那年你路过村口，见一群孩童围着老槐树起哄。</p>
    <p>树上蹲着个瘦小的女孩，衣裳破烂，膝盖上全是血痂，眼神却亮得吓人。</p>
    <p>你把她抱下来。她仰起头看了你很久，忽然跪下，重重磕了一个头：</p>
    <p class="center" style="color:#3f9e85;letter-spacing:.1em;">「我叫翠微。您收我做徒弟吧。」</p>
    <p>——从此，你有了个徒弟。</p>
    <button class="btn-main" id="btn-start">收 翠 微 为 徒</button>
  </div>
</div>

<!-- 特殊事件 -->
<div class="overlay hidden" id="event-overlay">
  <div class="card">
    <div class="event-tag">特 殊 事 件</div>
    <h2 id="event-title"></h2>
    <p id="event-text"></p>
    <div id="event-options"></div>
  </div>
</div>

<!-- 结局 -->
<div class="overlay hidden" id="ending">
  <div class="card">
    <span id="end-tag"></span>
    <h2 id="end-title"></h2>
    <p id="end-text"></p>
    <div class="end-attrs" id="end-attrs"></div>
    <div class="end-achieve" id="end-achieve" style="display:none;"></div>
    <button class="btn-main" onclick="location.reload()">重 来 一 世</button>
  </div>
</div>

<script>
/* ============ 数据定义 ============ */

const MONTHS = ['正月','二月','三月','四月','五月','六月','七月','八月','九月','十月','冬月','腊月'];

const ATTRS = [
  {key:'favor',   name:'好感度', short:'好感', color:'var(--favor)'},
  {key:'trust',   name:'信任值', short:'信任', color:'var(--trust)'},
  {key:'safety',  name:'安全感', short:'安全', color:'var(--safety)'},
  {key:'mood',    name:'心情',   short:'心情', color:'var(--mood)'},
  {key:'martial', name:'武功',   short:'武功', color:'var(--martial)'},
  {key:'health',  name:'健康',   short:'健康', color:'var(--health)'}
];
const AMAP = Object.fromEntries(ATTRS.map(a => [a.key, a]));

/* 日常行动（界面不显示数值） */
const DAILY = {
  train: {name:'练武', deltas:{favor:3, trust:2, safety:-1, mood:-3, martial:5, health:-2}},
  play:  {name:'陪玩', deltas:{favor:3, trust:3, safety:3,  mood:5,  martial:0, health:1}},
  cook:  {name:'做饭', deltas:{favor:3, trust:2, safety:0,  mood:0,  martial:0, health:-2}},
  shop:  {name:'逛街', deltas:{favor:3, trust:0, safety:3,  mood:5,  martial:-3, health:0}},
  study: {name:'学习', deltas:{favor:-2, trust:2, safety:2, mood:-3, martial:0, health:0}},
  spar:  {name:'对练', deltas:{favor:-2, trust:3, safety:-2, mood:-3, martial:3, health:0}},
  hike:  {name:'徒步', deltas:{favor:3, trust:0, safety:3,  mood:0,  martial:2, health:0}}
};

/* 特殊行动 */
const SPECIAL = {
  wulin:  {name:'参加武林大会', deltas:{favor:3,  trust:-8, safety:-8,  mood:-8, martial:15, health:-8}},
  doctor: {name:'就　医',       deltas:{favor:-8, trust:-8, safety:-15, mood:-4, martial:-8, health:18}}
};

/* 特殊事件库 */
const EVENTS = [
  {
    title:'家中缺钱',
    text:'米缸见了底。翠微抱着膝盖坐在门槛上，一小口一小口地啃着硬得像石头的饼，偷偷抬眼看你。',
    options:[
      {label:'直接离开赚钱', deltas:{favor:-1, trust:-5, safety:-10, mood:-5, health:-20}},
      {label:'不赚钱了，硬撑', deltas:{favor:10, trust:5, safety:20, mood:10, health:-20}},
      {label:'安慰小孩再走', deltas:{favor:5, safety:-5, mood:-10, health:-10}}
    ]
  },
  {
    title:'旧友来访',
    text:'一位多年不见的旧友忽然登门。翠微躲在门后，只露出半张脸，怯生生地望着你们说话。',
    options:[
      {label:'主动介绍给翠微', deltas:{favor:8, trust:5, safety:-10, mood:-8}},
      {label:'等时机合适了顺带相互介绍', deltas:{favor:3, trust:-8, safety:-6, mood:-5}},
      {label:'陪伴旧友', deltas:{favor:-5, trust:-3, safety:-8, mood:-6, martial:-3, health:-5}, item:'medicine'}
    ]
  },
  {
    title:'洞房花烛夜',
    once:true, minYear:3,
    text:'喜烛燃了半夜，你才想起还没告诉翠微这件事。她在门外站着，手里攥着一小块喜糖，眼神说不清是高兴还是别的什么。',
    options:[
      {label:'瞒着翠微结缘', deltas:{martial:15, safety:-30, favor:-15, trust:-15, mood:-15}},
      {label:'告诉翠微我只是你的师父，这是你的师娘', deltas:{trust:15, safety:15, favor:-10, mood:-10}},
      {label:'翠微不高兴，不结了', deltas:{favor:15, trust:10, mood:15, safety:30, martial:-10, health:-15},
        achieve:'我从没见过如此正常的师徒关系！'}
    ]
  },
  {
    title:'和外面的美人调情时被翠微看到',
    once:true, minYear:2,
    text:'街角酒肆，美人笑吟吟地替你斟酒。你余光扫到街对面——翠微抱着菜篮子站在那儿，一动不动。',
    options:[
      {label:'告诉翠微我的心里只有你师娘', deltas:{trust:10, martial:5, favor:-10, safety:-10, mood:-10}},
      {label:'把美人揽在怀里，亲一口', deltas:{martial:10, favor:-15, trust:-15, safety:-15, mood:-15},
        achieve:'我只是犯了全天下女人都会犯的错。'},
      {label:'假装没看见翠微，但是放开美人，好像无事发生', deltas:{martial:5, favor:-10, trust:-10, safety:-10, mood:-10}}
    ]
  },
  {
    title:'武林大会 · 翠微拿了倒数第一',
    once:true, minYear:1,
    text:'比武台上，翠微被对手一掌掀翻，摔得满身是灰。她爬起来，低着头走回你面前，不敢看你。',
    options:[
      {label:'我没你这么笨的徒弟！', deltas:{martial:20, mood:-25, favor:-10}},
      {label:'说翠微是笨蛋，但还是认命地继续教她', deltas:{martial:10, favor:5, trust:5, safety:-10, mood:-10}},
      {label:'管它第几名你都是最棒的！', deltas:{favor:10, trust:10, safety:10, mood:10, martial:-5}}
    ]
  },
  {
    title:'翠微的好朋友',
    once:true, minYear:2,
    text:'翠微最近常提起一个朋友，说那人对她很好很好，好到想跟她结缘。可翠微提起这事时，眼睛却总往你这边瞟。',
    options:[
      {label:'欣然接受，组织结缘', deltas:{safety:-20}},
      {label:'棒打鸳鸯的鸳', deltas:{favor:10, trust:10, safety:15}},
      {label:'抱走翠微，告诉好朋友这是你的徒弟，只能属于你', deltas:{safety:25, favor:10, trust:10, martial:-10},
        achieve:'师父我也有占有欲呢'}
    ]
  },
  {
    title:'翠微出门打架，打输了，嗷嗷大哭',
    text:'翠微捂着脸跑回来，一屁股坐在门槛上放声大哭，衣袖上还沾着泥。',
    options:[
      {label:'谁欺负的你？我给你报仇', deltas:{favor:10, trust:10, safety:10, mood:10, martial:-5}},
      {label:'督促孩子练武', deltas:{martial:15, safety:10, favor:-10, trust:-10, mood:-10}},
      {label:'和翠微对打，放水输给她', deltas:{favor:10, safety:10, mood:-10, martial:-5}}
    ]
  },
  {
    title:'翠微学会做饭了',
    text:'翠微端着一盘颜色可疑的菜走出来，眼睛亮晶晶的：「师父！我做的！」那菜看起来……不太美妙。',
    options:[
      {label:'夸奖翠微，一个人吃完', deltas:{mood:8, safety:8, trust:8, health:3}},
      {label:'尝两口，说我已经辟谷了，你吃就好', deltas:{mood:8, safety:8, trust:8, health:-5}},
      {label:'下厨再炒俩菜', deltas:{mood:8, safety:8, health:5, trust:-5}}
    ]
  },
  {
    title:'翠微追问你喜不喜欢她',
    once:true,
    text:'翠微扯着你的袖子，仰着头，问了一个她问过很多次的问题：「师父，你到底喜不喜欢我呀？」',
    options:[
      {label:'敷衍一下：我最喜欢你了', deltas:{mood:10, trust:5, safety:-10}},
      {label:'笑一下算了', deltas:{}},
      {label:'亲一口', deltas:{favor:25, safety:25, trust:-15},
        achieve:'不要违背本心啊师父酱！'}
    ]
  },
  {
    title:'一场梦境，也可能是平行世界',
    once:true,
    text:'梦里张灯结彩，翠微穿着喜服，站在结缘礼的堂前。她回头看你，眼神平静得像一潭水。',
    options:[
      {label:'送上祝福', deltas:{mood:10, trust:10, safety:10},
        achieve:'我们还是好师徒。'},
      {label:'抢亲', deltas:{mood:10, trust:10, safety:10, favor:-10},
        achieve:'你只是好奇。'},
      {label:'不来参加', deltas:{mood:-10, trust:-10, safety:-10},
        achieve:'师父，你好残忍。'}
    ]
  }
];

const ITEMS = {
  medicine: {name:'精贵药材', desc:'煎药服下，恢复健康。'}
};

const ENDINGS = {
  ending1:{tag:'好 结 局', name:'其乐融融', color:'#3f9e85',
    text:'七年后，翠微长成了亭亭玉立的姑娘。她依旧唤你师父，敬你、信你，眼里有光。逢年过节她会温一壶酒，坐在院子里絮絮叨叨说些琐事。你偶尔会想起那个蜷在树上的小乞丐，觉得这七年，值了。你们以师徒相称，相敬如宾，岁月静好。'},
  ending2:{tag:'好 结 局 ？', name:'对不起', color:'#d06060',
    text:'她跪在你面前，笑着说：「师父，对不起。」你伸手想去拉她，她却更快地拔出了剑。血溅在你的衣襟上，温热的。她终于不用再等一个等不到的答案了。你再也不用操心了。'},
  ending3:{tag:'？ 结 局', name:'欺师', color:'#a48fd0',
    text:'门外落了三天的雪。你被关在屋里，脚上系着链子。翠微端来热汤，蹲下身替你理了理衣领：「师父，外面冷，别出去了。」她的武功早已在你之上。你教出来的人，最后囚了你。'},
  ending4:{tag:'中 结 局', name:'相忘于江湖', color:'#7a9a90',
    text:'翠微走了，留了封信，只有四个字：「江湖再见。」你后来收了个新徒弟，是个皮小子，天天闯祸。你笑着骂他，心里偶尔空一下，也就一下。你们从此再没联系。'},
  ending5:{tag:'好 结 局 ？', name:'师父我恋爱了', color:'#dfa93a',
    text:'翠微带回来一个人，眉眼像你，说话的语气也像你。她笑着介绍：「师父，这是我男人。」那人恭恭敬敬地喊你师父。你应了。她找到一个很像你的人，然后就那样过完了一生。'},
  ending6:{tag:'坏 结 局', name:'你是坏师父', color:'#d06060',
    text:'翠微病了很久。你总说再等等，等忙完这阵子。等你忙完，她已经凉了。小小的身子蜷在床上，像你捡到她那天一样。你没有养好她。'},
  ending7:{tag:'无 结 局', name:'我们的故事还在发展', color:'#3f9e85',
    text:'翠微还没想好接下来要做什么。她坐在门槛上晃着腿，抬头问你：「师父，明天我们干嘛呀？」……看来你只能再养几天了。'}
};

/* ============ 状态 ============ */

const state = {
  year: 1,
  month: 1,
  stamina: 5,
  ap: 2,
  attrs: {favor:10, trust:-5, safety:-30, mood:50, martial:0, health:60},
  items: {medicine:0},
  achievements: [],
  firedOnce: new Set(),
  phase: 'intro'
};

let currentEvent = null;

/* ============ 工具函数 ============ */

const clamp = v => Math.max(-100, Math.min(100, v));

function applyDeltas(d){
  for (const k in d){
    if (state.attrs[k] !== undefined){
      state.attrs[k] = clamp(state.attrs[k] + d[k]);
    }
  }
}

function applyActionDeltas(deltas, isMedical){
  const eff = {};
  const weak = state.attrs.health < 30 && !isMedical;
  for (const k in deltas){
    let v = deltas[k];
    if (weak && v > 0) v = Math.round(v * 0.5);
    eff[k] = v;
    if (state.attrs[k] !== undefined) state.attrs[k] = clamp(state.attrs[k] + v);
  }
  return eff;
}

function addAchievement(name){
  if (!name || state.achievements.includes(name)) return;
  state.achievements.push(name);
  log(`获得成就：${name}`, 'achieve');
  renderAchievements();
}

const $ = id => document.getElementById(id);

/* ============ 属性面板 ============ */

const attrsBox = $('attrs');
function initAttrs(){
  attrsBox.innerHTML = ATTRS.map(a => `
    <div class="attr">
      <div class="attr-head">
        <span class="attr-name">${a.name}</span>
        <span class="attr-val" id="av-${a.key}">0</span>
      </div>
      <div class="bar"><div class="fill" id="af-${a.key}"></div></div>
    </div>
  `).join('');
}

function updateAttrs(){
  for (const a of ATTRS){
    const v = state.attrs[a.key];
    const valEl = $('av-' + a.key);
    valEl.textContent = v;
    valEl.style.color = v >= 0 ? a.color : '#d06060';

    const fill = $('af-' + a.key);
    fill.style.background = a.color;
    if (v >= 0){
      fill.style.left = '50%';
      fill.style.width = (v / 100 * 50) + '%';
    } else {
      const w = (-v) / 100 * 50;
      fill.style.left = (50 - w) + '%';
      fill.style.width = w + '%';
    }
  }
}

/* ============ 成就面板 ============ */

function renderAchievements(){
  const panel = $('achieve-panel');
  const list = $('achieve-list');
  if (state.achievements.length === 0){
    panel.style.display = 'none';
    return;
  }
  panel.style.display = 'block';
  list.innerHTML = state.achievements.map(a =>
    `<span class="achieve-tag"><span class="ico">🏆</span>${a}</span>`
  ).join('');
}

/* ============ 行动按钮（不显示数值） ============ */

const actionRefs = {};

function buildActions(){
  const dBox = $('daily-actions');
  for (const key in DAILY){
    const def = DAILY[key];
    const btn = document.createElement('button');
    btn.className = 'act-btn';
    btn.innerHTML = `<span class="act-name">${def.name}</span>`;
    btn.addEventListener('click', () => doAction('daily', key));
    dBox.appendChild(btn);
    actionRefs['daily_' + key] = btn;
  }

  const sBox = $('special-actions');
  for (const key in SPECIAL){
    const def = SPECIAL[key];
    const btn = document.createElement('button');
    btn.className = 'act-btn';
    btn.innerHTML = `<span class="act-name">${def.name}</span>`;
    btn.addEventListener('click', () => doAction('special', key));
    sBox.appendChild(btn);
    actionRefs['special_' + key] = btn;
  }
}

/* ============ 日志 ============ */

const logBox = $('log');
function log(html, cls){
  const el = document.createElement('div');
  el.className = 'log-item' + (cls ? ' ' + cls : '');
  el.innerHTML = html;
  logBox.appendChild(el);
  logBox.scrollTop = logBox.scrollHeight;
  while (logBox.children.length > 80) logBox.removeChild(logBox.firstChild);
}

/* ============ 渲染 ============ */

function render(){
  $('hud-time').textContent = `第 ${state.year} 年 ${MONTHS[state.month - 1]}`;
  $('hud-stamina').textContent = `${state.stamina} / 5`;
  const apMax = state.month === 1 ? 2 : 1;
  $('hud-ap').textContent = `${state.ap} / ${apMax}`;
  const used = (state.year - 1) * 12 + (state.month - 1);
  $('hud-left').textContent = `${Math.max(0, 84 - used)} 个月`;

  const hasMed = state.items.medicine > 0;
  $('hud-items').textContent = hasMed ? `精贵药材 ×${state.items.medicine}` : '空';

  updateAttrs();

  for (const key in DAILY){
    actionRefs['daily_' + key].disabled = (state.phase !== 'play' || state.stamina < 1);
  }
  for (const key in SPECIAL){
    actionRefs['special_' + key].disabled = (state.phase !== 'play' || state.ap < 1);
  }

  const wrap = $('item-actions-wrap');
  const box = $('item-actions');
  box.innerHTML = '';
  if (hasMed && state.phase === 'play'){
    wrap.style.display = 'block';
    const btn = document.createElement('button');
    btn.className = 'act-btn item-btn';
    btn.innerHTML = `<span class="act-name">使用精贵药材</span>`;
    btn.addEventListener('click', useMedicine);
    box.appendChild(btn);
  } else {
    wrap.style.display = 'none';
  }

  $('end-month').disabled = (state.phase !== 'play');
}

/* ============ 行动 ============ */

function doAction(type, key){
  if (state.phase !== 'play') return;
  const def = (type === 'daily' ? DAILY : SPECIAL)[key];

  if (type === 'daily'){
    if (state.stamina < 1) return;
    state.stamina--;
  } else {
    if (state.ap < 1) return;
    state.ap--;
  }

  const isMedical = (key === 'doctor');
  const weak = state.attrs.health < 30 && !isMedical;
  applyActionDeltas(def.deltas, isMedical);

  let msg = def.name;
  if (weak) msg += ` <span style="color:#d06060;font-size:11px;">（虚弱，收益减半）</span>`;
  log(msg);
  render();
}

/* 使用精贵药材：健康 +30 */
function useMedicine(){
  if (state.phase !== 'play' || state.items.medicine <= 0) return;
  state.items.medicine--;
  applyDeltas({health:30});
  log(`你煎了一副精贵药材，翠微的气色好了不少。`, 'item');
  render();
}

/* ============ 月份推进 ============ */

function startMonth(){
  state.stamina = 5;
  state.ap = (state.month === 1) ? 2 : 1;
  const extra = state.month === 1 ? '（岁首，行动点 +1）' : '';
  log(`—— 第 ${state.year} 年 ${MONTHS[state.month - 1]}${extra} ——`, 'sys');
  render();
}

function advanceMonth(){
  state.month++;
  if (state.month > 12){
    state.month = 1;
    state.year++;
  }
  if (state.year > 7){
    gameOver();
    return;
  }
  startMonth();
}

/* 月末：先自然衰减，再判定特殊事件 */
function endMonth(){
  if (state.phase !== 'play') return;

  const decay = {favor:-1, trust:-1, safety:-3, mood:-2, health:-1};
  applyDeltas(decay);
  log(`—— 月末 · 岁月流逝 ——`, 'sys');
  render();

  if (Math.random() < 0.32){
    showEvent();
    return;
  }
  advanceMonth();
}

/* ============ 特殊事件 ============ */

function showEvent(){
  const pool = EVENTS.filter(e => {
    if (e.once && state.firedOnce.has(e.title)) return false;
    if (e.minYear && state.year < e.minYear) return false;
    return true;
  });
  if (pool.length === 0){ advanceMonth(); return; }

  currentEvent = pool[Math.floor(Math.random() * pool.length)];
  state.phase = 'event';

  $('event-title').textContent = currentEvent.title;
  $('event-text').textContent = currentEvent.text;

  const box = $('event-options');
  box.innerHTML = '';
  currentEvent.options.forEach((opt, i) => {
    const btn = document.createElement('button');
    btn.className = 'opt-btn';
    let extra = '';
    if (opt.item) extra = `<span class="opt-eff">获得道具：${ITEMS[opt.item].name}</span>`;
    btn.innerHTML = `<span class="opt-label">${'ABC'[i]}.</span>${opt.label}${extra}`;
    btn.addEventListener('click', () => resolveEvent(i));
    box.appendChild(btn);
  });

  $('event-overlay').classList.remove('hidden');
  log(`【特殊事件】${currentEvent.title}`, 'event');
  render();
}

function resolveEvent(idx){
  const opt = currentEvent.options[idx];
  applyDeltas(opt.deltas);
  log(`　选择「${opt.label}」`, 'event');

  if (opt.item){
    state.items[opt.item] = (state.items[opt.item] || 0) + 1;
    log(`　获得「${ITEMS[opt.item].name}」×1（可在行囊中随时使用）`, 'item');
  }
  if (opt.achieve){
    addAchievement(opt.achieve);
  }
  if (currentEvent.once){
    state.firedOnce.add(currentEvent.title);
  }

  $('event-overlay').classList.add('hidden');
  currentEvent = null;
  state.phase = 'play';
  advanceMonth();
}

/* ============ 结局判定 ============ */

function determineEnding(a){
  if (a.health < 10) return 'ending6';

  if (a.favor > 70 && a.trust < 30 && a.safety < -30 && a.mood < 20 && a.health < 40)
    return 'ending2';

  if (a.favor > 70 && a.trust > 60 && a.safety < -10 && a.martial > 80)
    return 'ending3';

  if (a.favor > 60 && a.trust > 70 && a.safety > 70 && a.mood > 60)
    return 'ending1';

  if (a.favor > 70 && a.trust < 60 && a.safety < 30 && a.mood < 40)
    return 'ending5';

  if (a.favor < 40 && a.trust < 50 && a.safety < 30)
    return 'ending4';

  return 'ending7';
}

function gameOver(){
  state.phase = 'end';
  render();

  const id = determineEnding(state.attrs);
  const e = ENDINGS[id];

  $('end-tag').textContent = e.tag;
  $('end-tag').style.color = e.color;
  $('end-title').textContent = e.name;
  $('end-title').style.color = e.color;
  $('end-text').textContent = e.text;

  $('end-attrs').innerHTML = ATTRS.map(a =>
    `<span>${a.name}<br><b style="color:${a.color}">${state.attrs[a.key]}</b></span>`
  ).join('');

  const achBox = $('end-achieve');
  if (state.achievements.length > 0){
    achBox.style.display = 'block';
    achBox.innerHTML = '达成成就：' + state.achievements.map(a => `「${a}」`).join('　');
  } else {
    achBox.style.display = 'none';
  }

  log(`—— 七 年 已 尽 ——`, 'sys');
  log(`【${e.tag}】${e.name}`, 'event');

  $('ending').classList.remove('hidden');
}

/* ============ 启动 ============ */

function startGame(){
  $('intro').classList.add('hidden');
  state.phase = 'play';

  log('你在村口的老槐树下，捡到了那个叫翠微的小乞丐。她磕了一个头，认你做了师父。', 'sys');
  log('（提示：属性会随岁月自然流逝；健康低于30时行动收益减半；特殊事件可能获得道具或成就。）', 'sys');
  startMonth();
}

initAttrs();
buildActions();
updateAttrs();
renderAchievements();
render();

$('btn-start').addEventListener('click', startGame);
$('end-month').addEventListener('click', endMonth);
</script>
</body>
</html>
