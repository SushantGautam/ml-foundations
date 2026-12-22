<script setup>
import { ref, computed, onMounted, onBeforeUnmount, watch } from 'vue'
import JXG from 'jsxgraph'
// JSXGraph 1.12.2 exports only its JS entry; load the packaged CSS by relative path.
import '../node_modules/jsxgraph/distrib/jsxgraph.css'

const props = defineProps({ kind: { type: String, required: true } })
const host = ref(null)
let board
const a = ref(1), b = ref(0), c = ref(1)
const slope = ref(1.2), intercept = ref(2)
const sigma = ref(1)
const logitW = ref(0.5), logitB = ref(0)
const hidden = ref(false), threshold = ref(1)
const p = ref(1), sensitivity = ref(90), falsePositive = ref(5)
const heads = ref(0), tosses = ref(0)
const eta = ref(0.2), w = ref(-2), steps = ref(0)
const complex = ref(false)
const angle = ref(20), offset = ref(0)
const vectorText = ref('')
const train = [[-3,-2.8],[-1.5,-0.8],[0,0.7],[1.5,1.1],[3,3.8]]
const test = [[-2.6,-2.6],[-0.8,-0.8],[0.8,0.8],[2.5,2.5]]
// Flats: x = area / 10 m², y = price / 10. Matches the table in the opening challenge.
const regression = [[3,6.1],[4,8.2],[5,9.8],[6,11.8],[7,14.3],[8,16.3]]
const binary = [[-3,0],[-2,0],[-1,0],[-0.5,1],[0.5,0],[1,1],[2,1],[3,1]]
const gauss = () => Math.sqrt(-2*Math.log(1-Math.random()))*Math.cos(2*Math.PI*Math.random())
const xs = Array.from({length:30},(_,i)=>3+i*6/29)
const zs = ref(xs.map(gauss))
const noiseMse = computed(()=>sigma.value**2*zs.value.reduce((s,z)=>s+z*z,0)/zs.value.length)
function resample() { zs.value = xs.map(gauss) }
const prob = x => 1/(1+Math.exp(-(logitW.value*x+logitB.value)))
// log(1 + e^z) form stays finite for large |z|
const softplus = z => Math.max(z,0)+Math.log1p(Math.exp(-Math.abs(z)))
const crossEntropy = computed(()=>binary.reduce((s,[x,y])=>{
  const z = logitW.value*x+logitB.value
  return s+softplus(y?-z:z)
},0)/binary.length)
const relu = v => Math.max(v,0)
const mlpScore = computed(()=>xor.filter(([x,y,label])=>Number(relu(x+y)+relu(-x-y)>threshold.value)===label).length)
const xor = [[-1,-1,1],[-1,1,0],[1,-1,0],[1,1,1]]
const meanError = (data, f) => data.reduce((s,[x,y])=>s+(y-f(x))**2,0)/data.length
const mse = computed(()=>meanError(regression,x=>slope.value*x+intercept.value))
const posterior = computed(()=>{
  const tp = p.value*sensitivity.value/100
  const fp = (100-p.value)*falsePositive.value/100
  return tp+fp===0 ? null : 100*tp/(tp+fp)
})
function toss(n) {
  for(let i=0;i<n;i++) if(Math.random()<0.5) heads.value++
  tosses.value+=n
}
function step(n=1) {
  for(let i=0;i<n;i++){
    if(Math.abs(w.value)>10000) break
    w.value -= eta.value*2*(w.value-2)
    steps.value++
  }
}
function polynomial(x) {
  return train.reduce((sum,[xi,yi],i)=>sum+yi*train.reduce((prod,[xj],j)=>i===j?prod:prod*(x-xj)/(xi-xj),1),0)
}
const meanX = train.reduce((s,[x])=>s+x,0)/train.length
const meanY = train.reduce((s,[,y])=>s+y,0)/train.length
const fitSlope = train.reduce((s,[x,y])=>s+(x-meanX)*(y-meanY),0)/train.reduce((s,[x])=>s+(x-meanX)**2,0)
const fit = x => complex.value ? polynomial(x) : meanY+fitSlope*(x-meanX)
const score = computed(()=>xor.filter(([x,y,label])=>Number(Math.cos(angle.value*Math.PI/180)*x+Math.sin(angle.value*Math.PI/180)*y+offset.value>0)===label).length)
const blue = '#2563eb', orange = '#ea580c', green = '#059669'
const fixed = {fixed:true,highlight:false,withLabel:false}
const plotKinds = ['vector','dot','matrix','regression','gradient','generalization','xor','noise','sigmoid','mlp']
function point(x,y,color=blue,extra={}) {
  return board.create('point',[x,y],{...fixed,size:4,strokeColor:color,fillColor:color,...extra})
}
function segment(p1,p2,color=blue,extra={}) {
  return board.create('segment',[p1,p2],{...fixed,strokeColor:color,strokeWidth:2,...extra})
}
function arrow(p1,p2,color=blue) {
  return board.create('arrow',[p1,p2],{...fixed,strokeColor:color,strokeWidth:3})
}
function graph(f,min,max,color=green) {
  return board.create('functiongraph',[f,min,max],{...fixed,strokeColor:color,strokeWidth:3})
}
onMounted(()=>{
  if(!plotKinds.includes(props.kind)) return
  const bounds = {
    vector:[-4,4,4,-4],dot:[-4,4,4,-4],matrix:[-4,4,4,-4],
    noise:[1.5,22,10,0],sigmoid:[-4,1.3,4,-0.25],mlp:[-2.2,3,3.2,-2.2],regression:[-0.8,20,10,-2],gradient:[-5,20,7,-2],generalization:[-4,5,4,-5],xor:[-3,3,3,-3]
  }
  board = JXG.JSXGraph.initBoard(host.value,{
    boundingbox:bounds[props.kind],axis:true,showCopyright:false,showNavigation:false,
    pan:{enabled:false},zoom:{enabled:false},keepaspectratio:['vector','dot','matrix','xor','mlp'].includes(props.kind)
  })
  board.suspendUpdate()
  if(props.kind==='vector'||props.kind==='dot'){
    const o=point(0,0,'#64748b',{visible:false})
    const u=point(2,1,blue,{fixed:false,name:'u',withLabel:true})
    arrow(o,u)
    const v=props.kind==='dot'?point(-1,2,orange,{fixed:false,name:'v',withLabel:true}):null
    if(v) arrow(o,v,orange)
    const refresh=()=>{
      if(v){
        const d=u.X()*v.X()+u.Y()*v.Y()
        const norm=Math.hypot(u.X(),u.Y())*Math.hypot(v.X(),v.Y())
        vectorText.value='Dot = '+d.toFixed(2)+' · cosine = '+(norm>0?(d/norm).toFixed(2):'undefined')
      }else vectorText.value='u = ('+u.X().toFixed(1)+', '+u.Y().toFixed(1)+') · length = '+Math.hypot(u.X(),u.Y()).toFixed(2)
    }
    u.on('drag',refresh); if(v)v.on('drag',refresh); refresh()
  }
  if(props.kind==='matrix'){
    const corners=[[-1,-1],[1,-1],[1,1],[-1,1]]
    const original=corners.map(([x,y])=>point(x,y,blue,{visible:false}))
    const transformed=corners.map(([x,y])=>point(()=>a.value*x+b.value*y,()=>c.value*y,green,{visible:false}))
    for(let i=0;i<4;i++){segment(original[i],original[(i+1)%4],blue,{dash:2});segment(transformed[i],transformed[(i+1)%4],green)}
    const o=point(0,0,blue,{visible:false})
    arrow(o,point(()=>a.value,0,green,{visible:false}),green)
    arrow(o,point(()=>b.value,()=>c.value,orange,{visible:false}),orange)
  }
  if(props.kind==='regression'){
    regression.forEach(([x,y])=>{
      const observed=point(x,y)
      const predicted=point(x,()=>slope.value*x+intercept.value,orange,{visible:false})
      segment(observed,predicted,orange,{dash:2})
    })
    graph(x=>slope.value*x+intercept.value,-1,10)
  }
  if(props.kind==='noise'){
    graph(x=>2*x,1.5,10)
    xs.forEach((x,i)=>point(x,()=>2*x+sigma.value*zs.value[i],blue,{size:3}))
  }
  if(props.kind==='sigmoid'){
    binary.forEach(([x,y])=>point(x,y,y?blue:orange,{size:5}))
    graph(prob,-4,4)
  }
  if(props.kind==='mlp'){
    xor.forEach(([x,y,label])=>point(
      ()=>hidden.value?relu(x+y):x,
      ()=>hidden.value?relu(-x-y):y,
      label?blue:orange,{size:7}))
    const boundary=(k,visible)=>{
      const p=t=>point(()=>t,()=>k()-t,green,{visible:false})
      board.create('line',[p(0),p(1)],{...fixed,strokeColor:green,strokeWidth:3,visible})
    }
    boundary(()=>threshold.value,true)
    boundary(()=>-threshold.value,()=>!hidden.value)
  }
  if(props.kind==='gradient'){
    graph(x=>(x-2)**2,-5,7)
    point(()=>w.value,()=>(w.value-2)**2,orange,{size:6})
  }
  if(props.kind==='generalization'){
    train.forEach(([x,y])=>point(x,y))
    test.forEach(([x,y])=>point(x,y,orange,{face:'diamond'}))
    graph(fit,-4,4)
  }
  if(props.kind==='xor'){
    xor.forEach(([x,y,label])=>point(x,y,label?blue:orange,{size:6}))
    const nx=()=>Math.cos(angle.value*Math.PI/180), ny=()=>Math.sin(angle.value*Math.PI/180)
    const linePoint=t=>point(()=>-offset.value*nx()-t*ny(),()=>-offset.value*ny()+t*nx(),green,{visible:false})
    board.create('line',[linePoint(-3),linePoint(3)],{...fixed,strokeColor:green,strokeWidth:3})
  }
  board.unsuspendUpdate()
})
watch([a,b,c,slope,intercept,w,complex,angle,offset,sigma,zs,logitW,logitB,hidden,threshold],()=>board?.update())
onBeforeUnmount(()=>{if(board)JXG.JSXGraph.freeBoard(board)})
</script>

<template>
  <div class="experiment">
    <div v-if="plotKinds.includes(kind)" ref="host" class="jxgbox plot" aria-label="Interactive mathematical plot"></div>
    <template v-if="kind==='vector'||kind==='dot'">
      <p class="metric">{{ vectorText }}</p>
      <p class="hint">Drag the colored endpoints.</p>
    </template>
    <template v-if="kind==='matrix'">
      <label>x stretch <input v-model.number="a" type="range" min="-2" max="2" step=".1"> {{ a.toFixed(1) }}</label>
      <label>shear <input v-model.number="b" type="range" min="-2" max="2" step=".1"> {{ b.toFixed(1) }}</label>
      <label>y stretch <input v-model.number="c" type="range" min="-2" max="2" step=".1"> {{ c.toFixed(1) }}</label>
      <p class="hint">Blue: original · green: transformed</p>
    </template>
    <template v-if="kind==='coin'">
      <p class="metric">{{ tosses ? (100*heads/tosses).toFixed(1)+'% heads' : 'Ready to flip' }}</p>
      <div class="bar"><span :style="{width:(tosses?100*heads/tosses:0)+'%'}"></span></div>
      <p>{{ heads }} heads · {{ tosses-heads }} tails · {{ tosses }} flips</p>
      <div class="controls"><button @click="toss(10)">+10 flips</button><button @click="toss(1000)">+1000 flips</button><button @click="heads=0;tosses=0">Reset</button></div>
      <p class="hint">Reference: 50%. Reset and repeat to compare variability.</p>
    </template>
    <template v-if="kind==='bayes'">
      <label>Prevalence <input v-model.number="p" type="range" min="0.1" max="50" step=".1"> {{p.toFixed(1)}}%</label>
      <label>Sensitivity <input v-model.number="sensitivity" type="range" min="0" max="100"> {{sensitivity}}%</label>
      <label>False positives <input v-model.number="falsePositive" type="range" min="0" max="100"> {{falsePositive}}%</label>
      <p class="metric">{{posterior===null?'No positive results':posterior.toFixed(1)+'% chance given positive'}}</p>
      <div class="bar"><span :style="{width:(posterior??0)+'%'}"></span></div>
      <p>Expected true positives: {{(100*p*sensitivity/100).toFixed(1)}} / 10,000</p>
      <p>Expected false positives: {{(100*(100-p)*falsePositive/100).toFixed(1)}} / 10,000</p>
      <p class="hint">Blue: true positives among positive results; orange: false positives.</p>
    </template>
    <template v-if="kind==='regression'">
      <label>Weight <input v-model.number="slope" type="range" min="0" max="3" step=".05"> {{slope.toFixed(2)}}</label>
      <label>Bias <input v-model.number="intercept" type="range" min="-3" max="5" step=".05"> {{intercept.toFixed(2)}}</label>
      <p class="metric">MSE {{mse.toFixed(3)}}</p>
      <p class="hint">Blue: flats · green: model · orange: residuals</p>
    </template>
    <template v-if="kind==='noise'">
      <label>Noise σ <input v-model.number="sigma" type="range" min="0" max="2.5" step=".1"> {{sigma.toFixed(1)}}</label>
      <div class="controls"><button @click="resample()">New sample</button></div>
      <p class="metric">σ² = {{(sigma**2).toFixed(2)}} · sample MSE {{noiseMse.toFixed(2)}}</p>
      <p class="hint">Green: true rule y = 2x · blue: what we observe</p>
    </template>
    <template v-if="kind==='sigmoid'">
      <label>Weight <input v-model.number="logitW" type="range" min="-2" max="6" step=".1"> {{logitW.toFixed(1)}}</label>
      <label>Bias <input v-model.number="logitB" type="range" min="-4" max="4" step=".1"> {{logitB.toFixed(1)}}</label>
      <p class="metric">Cross-entropy {{crossEntropy.toFixed(3)}}</p>
      <p class="hint">Blue: class 1 · orange: class 0 · green: p(class 1 | x)</p>
    </template>
    <template v-if="kind==='mlp'">
      <div class="controls"><button @click="hidden=false" :aria-pressed="!hidden">Input space (x₁, x₂)</button><button @click="hidden=true" :aria-pressed="hidden">Hidden space (h₁, h₂)</button></div>
      <label>Threshold <input v-model.number="threshold" type="range" min="0" max="2.5" step=".1"> {{threshold.toFixed(1)}}</label>
      <p class="metric">Accuracy: {{mlpScore*25}}%</p>
      <p class="hint">Blue: positive · orange: negative</p>
    </template>
    <template v-if="kind==='gradient'">
      <label>Learning rate <input v-model.number="eta" type="range" min=".05" max="1.25" step=".05"> {{eta.toFixed(2)}}</label>
      <div class="controls"><button @click="step()">Step</button><button @click="step(10)">10 steps</button><button @click="w=-2;steps=0">Reset</button></div>
      <p class="metric">w = {{w.toFixed(2)}} · loss = {{((w-2)**2).toFixed(2)}}</p>
      <p class="hint">{{steps}} updates. {{Math.abs(w-2)>4?'Moving outside the plot!':''}}</p>
    </template>
    <template v-if="kind==='generalization'">
      <div class="controls"><button @click="complex=false" :aria-pressed="!complex">Linear</button><button @click="complex=true" :aria-pressed="complex">Degree 4</button></div>
      <p class="metric">Train {{meanError(train,fit).toFixed(3)}} · Test {{meanError(test,fit).toFixed(3)}}</p>
      <p class="hint">Blue circles: train · orange diamonds: held out. MSE shown.</p>
    </template>
    <template v-if="kind==='xor'">
      <label>Angle <input v-model.number="angle" type="range" min="0" max="360"> {{angle}}°</label>
      <label>Offset <input v-model.number="offset" type="range" min="-2" max="2" step=".05"> {{offset.toFixed(2)}}</label>
      <p class="metric">Accuracy: {{score*25}}%</p>
      <p class="hint">Blue = positive class. Positive side follows the line normal.</p>
    </template>
  </div>
</template>

<style scoped>
.experiment { margin: 0.4rem 0 0 0.7rem; font-size: 15px; color:#172554; }
.plot { width:100%; height:218px; border:1px solid #cbd5e1; border-radius:8px; background:#fff; }
label { display:flex; align-items:center; gap:0.6rem; margin:0.4rem 0; font-size:14px; }
input[type=range] { flex:1; min-width:70px; accent-color:#2563eb; }
.metric { font-weight:700; font-size:19px; margin:0.45rem 0; font-variant-numeric:tabular-nums; }
.hint { color:#475569; font-size:13px; margin:0.35rem 0; }
.controls { display:flex; gap:0.5rem; flex-wrap:wrap; margin:0.45rem 0; }
button { border:1px solid #93c5fd; background:#eff6ff; border-radius:6px; padding:0.3rem 0.6rem; cursor:pointer; }
button[aria-pressed=true] { background:#2563eb; color:white; }
.bar { height:32px; border-radius:6px; overflow:hidden; background:#fed7aa; margin:1rem 0; }
.bar span { display:block; height:100%; background:#2563eb; transition:width .15s; }
</style>
