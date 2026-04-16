<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>机遇编舞·8动作生成器</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;font-family:system-ui,-apple-system,BlaskMacSystemFont,"Microsoft YaHei",sans-serif}
body{background:#f2f7ff;padding:20px;max-width:960px;margin:0 auto}
.title{text-align:center;font-size:26px;color:#1d2b5a;margin-bottom:10px}
.round{text-align:center;font-size:20px;color:#4a6cf3;font-weight:bold;margin-bottom:20px}
.panel{background:#fff;border-radius:16px;padding:22px;margin-bottom:20px;box-shadow:0 4px 12px rgba(0,0,0,0.08)}
.zone-title{font-size:18px;color:#333;margin-bottom:10px;font-weight:500}
.btn{width:100%;padding:20px;font-size:19px;border:none;border-radius:12px;background:#4a6cf3;color:white;cursor:pointer;margin:8px 0;font-weight:bold}
.btn:disabled{background:#d0d8f7;color:#888}
.reset{background:#ff4d4f}
.undo{background:#1890ff}
.copy{background:#00b42a;margin-top:10px}
.result{font-size:26px;font-weight:bold;text-align:center;margin:12px 0;color:#222;min-height:36px}
.action-result{font-size:24px;color:#4a6cf3 !important}
.log-box{margin-top:12px}
.log-item{padding:12px 14px;background:#edf2ff;border-radius:10px;margin-bottom:8px;font-size:17px}
.footer{text-align:center;color:#666;margin-top:20px;font-size:14px}
.highlight{animation:highlight 0.5s ease}
@keyframes highlight{
  0%{transform:scale(1)}
  50%{transform:scale(1.12)}
  100%{transform:scale(1)}
}
</style>
</head>
<body>

<div class="panel">
  <div class="zone-title">鲁道夫·冯·拉班 (Rudolf von Laban) 介绍</div>
  <p style="text-align:justify; line-height:1.6; color:#444; margin:15px 0;">
    鲁道夫·冯·拉班（1879-1958）是匈牙利出生的舞蹈理论家、编舞家和舞蹈教育家，被誉为现代舞理论之父。他对舞蹈艺术的主要贡献包括：
  </p>
  <ul style="text-align:left; line-height:1.6; color:#444; margin:15px 20px;">
    <li><strong>拉班舞谱（Labanotation）</strong>：发明了一套系统的舞蹈记谱法，使舞蹈动作能够被精确记录和复现。</li>
    <li><strong>拉班动作分析（Laban Movement Analysis, LMA）</strong>：提出了包括身体、力效、空间和关系四个维度的动作分析体系。</li>
    <li><strong>力效理论（Effort Theory）</strong>：定义了8种基本力效（冲击、浮动、砍动、滑动、轻敲、扭动、压动、弹动），成为现代舞动作分析的核心。</li>
    <li><strong>空间和谐理论</strong>：研究了动作与空间的关系，提出了二十面体空间模型。</li>
  </ul>
  <p style="text-align:justify; line-height:1.6; color:#444; margin:15px 0;">
    拉班的理论对默斯·坎宁汉的机遇编舞法产生了深远影响。坎宁汉运用拉班的力效理论和空间概念，结合机遇法（Chance Procedures）创造了独特的编舞方法论。
  </p>
</div>

<div class="title">默斯·坎宁汉 · 机遇编舞法</div>
<div class="round" id="roundText">第 1 轮 / 共 8 轮</div>

<div class="panel">
  <div class="zone-title">默斯·坎宁汉 (Merce Cunningham)</div>
  <img src="默斯·坎宁汉.jpg" alt="默斯·坎宁汉" style="width:100%; max-width:400px; display:block; margin:10px auto; border-radius:8px;">
  <p style="text-align:center; color:#666; margin-top:10px;">机遇编舞法的创始人，美国现代舞蹈家、编舞家</p>
</div>

<div class="panel">
  <div class="zone-title">鲁道夫·冯·拉班 (Rudolf von Laban)</div>
  <img src="拉班对西方现代舞的贡献.jpg" alt="拉班对西方现代舞的贡献" style="width:100%; max-width:400px; display:block; margin:10px auto; border-radius:8px;">
  <p style="text-align:center; color:#666; margin-top:10px;">拉班舞谱和拉班动作分析的创始人，现代舞理论家</p>
</div>

<div class="panel">
  <div class="zone-title">① 抽身体部位</div>
  <button class="btn" id="partBtn">点我随机抽取</button>
  <div class="result" id="partRes"></div>
</div>

<div class="panel">
  <div class="zone-title">② 抽力效（8种）</div>
  <button class="btn" id="forceBtn" disabled>点我随机抽取</button>
  <div class="result" id="forceRes"></div>
</div>

<div class="panel">
  <div class="zone-title">③ 抽空间方位（24种）</div>
  <button class="btn" id="posBtn" disabled>点我随机抽取</button>
  <div class="result" id="posRes"></div>
</div>

<div class="panel">
  <div class="zone-title">本轮生成动作</div>
  <div class="result action-result" id="actionRes"></div>
  <button class="btn" id="saveBtn" disabled>✔ 保存此动作 · 进入下一轮</button>
</div>

<div class="panel">
  <div class="zone-title">已生成动作记录（8个满额）</div>
  <div class="log-box" id="logBox"></div>
  <button class="btn undo" id="undoBtn">↶ 撤销上一轮</button>
  <button class="btn reset" id="resetBtn">🔄 全部重新开始</button>
  <button class="btn copy" id="copyBtn">📋 复制全部8个动作</button>
</div>

<div class="footer">适用于舞蹈编创课 · 机遇动作生成工具</div>

<script>
const parts = ['头','胸','左肩','右肩','左手','右手','腰','胯','左腿','右腿','左脚','右脚']
const forces = ['冲击','浮动','砍动','滑动','轻敲','扭动','压动','弹动']
const positions = [
'前中位','前低位','前高位',
'左斜前位','左斜前低位','左斜前高位',
'左中位','左低位','左高位',
'左斜后位','左斜后低位','左斜后高位',
'后中位','后高位','后低位',
'右斜后位','右斜后低位','右斜后高位',
'右中位','右低位','右高位',
'右斜前位','右斜前低位','右斜前高位'
]

const $ = id => document.getElementById(id)
function rand(arr){ return arr[Math.floor(Math.random()*arr.length)] }

let round = 1
const maxRound = 8
let records = []
let current = { part:'', force:'', pos:'' }

function updateRound(){
  $('roundText').innerText = `第 ${round} 轮 / 共 ${maxRound} 轮`
}

function playSound(){
  try {
    let audio = new Audio('data:audio/wav;base64,UklGRnoGAABXQVZFZm10IBAAAAABAAEAQB8AAEAfAAABAAgAZGF0YQoGAACBhYqFbF1fdJivrJBhNjVgodDbq2EcBj+a2/LDciUFLIHO8tiJNwgZaLvt559NEAxQp+PwtmMcBjiR1/LMeSwFJHfH8N2QQAoUXrTp66hVFApGn+DyvmImBze5u+wVRwASe7UAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=')
    audio.volume = 0.3
    audio.play()
  } catch(e){}
}

function renderRecords(){
  $('logBox').innerHTML = records.map((r,i) =>
    `<div class="log-item">第${i+1}轮：${r.part} ｜ ${r.force} ｜ ${r.pos}</div>`
  ).join('')
}

function highlight(id){
  $(id).classList.add('highlight')
  setTimeout(()=>$(id).classList.remove('highlight'), 500)
}

// 部位
$('partBtn').onclick = () => {
  current.part = rand(parts)
  $('partRes').innerText = current.part
  highlight('partRes')
  playSound()
  $('forceBtn').disabled = false
  $('posBtn').disabled = true
  $('saveBtn').disabled = true
}

// 力效
$('forceBtn').onclick = () => {
  current.force = rand(forces)
  $('forceRes').innerText = current.force
  highlight('forceRes')
  playSound()
  $('posBtn').disabled = false
}

// 方位
$('posBtn').onclick = () => {
  current.pos = rand(positions)
  $('posRes').innerText = current.pos
  highlight('posRes')
  playSound()
  $('actionRes').innerText = `${current.part} + ${current.force} + ${current.pos}`
  highlight('actionRes')
  $('saveBtn').disabled = false
}

// 保存
$('saveBtn').onclick = () => {
  records.push({...current})
  renderRecords()
  if(round >= maxRound){
    alert('✅ 已完成8轮机遇动作生成！')
    $('partBtn').disabled = true
    $('forceBtn').disabled = true
    $('posBtn').disabled = true
    $('saveBtn').disabled = true
    return
  }
  round++
  updateRound()
  current = { part:'', force:'', pos:'' }
  $('partRes').innerText = ''
  $('forceRes').innerText = ''
  $('posRes').innerText = ''
  $('actionRes').innerText = ''
  $('forceBtn').disabled = true
  $('posBtn').disabled = true
  $('saveBtn').disabled = true
}

// 撤销
$('undoBtn').onclick = () => {
  if(records.length === 0) return
  records.pop()
  round = Math.max(1, round - 1)
  updateRound()
  renderRecords()
  $('partBtn').disabled = false
  $('forceBtn').disabled = true
  $('posBtn').disabled = true
  $('saveBtn').disabled = true
}

// 重置
$('resetBtn').onclick = () => {
  round = 1
  records = []
  current = { part:'', force:'', pos:'' }
  updateRound()
  renderRecords()
  $('partRes').innerText = ''
  $('forceRes').innerText = ''
  $('posRes').innerText = ''
  $('actionRes').innerText = ''
  $('partBtn').disabled = false
  $('forceBtn').disabled = true
  $('posBtn').disabled = true
  $('saveBtn').disabled = true
}

// 复制
$('copyBtn').onclick = () => {
  if(records.length === 0) return
  const text = records.map((r,i) => `第${i+1}轮：${r.part}｜${r.force}｜${r.pos}`).join('\n')
  navigator.clipboard.writeText(text).then(()=>{
    alert('📋 已复制全部动作到剪贴板')
  })
}

updateRound()
</script>
</body>
</html>
