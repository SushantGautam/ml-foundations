<script setup>
import { ref, computed, onMounted, onBeforeUnmount, watch } from 'vue'
import JXG from 'jsxgraph'
// JSXGraph 1.12.2 exports only its JS entry; load the packaged CSS by relative path.
import '../node_modules/jsxgraph/distrib/jsxgraph.css'

const props = defineProps({ kind: { type: String, required: true } })
const host = ref(null)
let board
const a = ref(1), b = ref(0), c = ref(1)
const slope = ref(10), intercept = ref(20)
const sigma = ref(10)
const logitW = ref(0.5), logitB = ref(0)
const hidden = ref(false), threshold = ref(1)
const p = ref(5), sensitivity = ref(80), falsePositive = ref(20)
// Coin demo: every run keeps its path of [flips so far, % heads] so runs can be compared.
const runs = ref([{heads:0,tosses:0,path:[],recent:[]}])
const run = computed(()=>runs.value[runs.value.length-1])
const eta = ref(0.2), w = ref(-2), steps = ref(0)
const fitKind = ref('line')
const angle = ref(20), offset = ref(0)
const ride = ref([7,20])
const mu = ref(150), sd = ref(10)
const pdf = x => Math.exp(-((x-mu.value)**2)/(2*sd.value**2))/(sd.value*Math.sqrt(2*Math.PI))
// Narrow valley L = x^2/200 + y^2: nearly flat along x, steep along y.
const valley = ([x,y]) => x*x/200+y*y
const optSteps = ref(0)
function descend(kind,total){
  let q=[-9,3], vel=[0,0], m=[0,0], s=[0,0]
  const path=[q]
  for(let t=1;t<=total;t++){
    const g=[q[0]/100,2*q[1]]
    let d
    if(kind==='gd') d=g.map(gi=>0.9*gi)
    else if(kind==='momentum'){ vel=vel.map((vi,i)=>0.85*vi+g[i]); d=vel.map(vi=>0.6*vi) }
    else {
      m=m.map((mi,i)=>0.9*mi+0.1*g[i]); s=s.map((si,i)=>0.999*si+0.001*g[i]**2)
      d=m.map((mi,i)=>(mi/(1-0.9**t))/(Math.sqrt(s[i]/(1-0.999**t))+1e-8))
    }
    q=[q[0]-d[0],q[1]-d[1]]
    path.push(q)
  }
  return path
}
const paths = computed(()=>({gd:descend('gd',optSteps.value),momentum:descend('momentum',optSteps.value),adam:descend('adam',optSteps.value)}))
const lossNow = k => valley(paths.value[k][optSteps.value]).toFixed(3)
const pair = ref([25,0.5,7,20])
const dot = computed(()=>pair.value[0]*pair.value[2]+pair.value[1]*pair.value[3])
const n = v => (v<0 ? '(−'+Math.abs(v)+')' : String(v))
const r = v => Number(v.toFixed(2))
const train = [[-3,-3],[-1.5,-2.7],[0,1.2],[1.5,0.3],[3,3]]
const test = [[-2.4,-2.4],[-0.8,-0.8],[0.8,0.8],[2.4,2.4]]
// Rides: x = distance in km, y = fare in NPR. Matches the table in the opening challenge.
const regression = [[2,102],[3,123],[4,151],[5,174],[6,202],[7,223]]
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
// Kept out of the template: the compiler dropped the brackets in (posterior??0)+'%', leaving no unit.
const posteriorWidth = computed(()=>`${posterior.value ?? 0}%`)
const maxFlips = 10000
function toss(count) {
  let { heads, tosses } = run.value
  const path = [...run.value.path]
  const recent = [...run.value.recent]
  // One random byte per flip from the browser's cryptographic generator; its lowest bit is the coin.
  const bytes = crypto.getRandomValues(new Uint8Array(count))
  for(let i=0;i<count && tosses<maxFlips;i++){
    const head = (bytes[i] & 1) === 1
    if(head) heads++
    tosses++
    recent.push(head ? 'H' : 'T')
    // every flip at first, then every 1%: enough for a log axis
    if(tosses<=100 || tosses%Math.ceil(tosses/100)===0 || i===count-1) path.push([tosses,100*heads/tosses])
  }
  runs.value = [...runs.value.slice(0,-1), {heads,tosses,path,recent:recent.slice(-12)}]
}
function newRun() { if(run.value.tosses) runs.value = [...runs.value, {heads:0,tosses:0,path:[],recent:[]}] }
function clearRuns() { runs.value = [{heads:0,tosses:0,path:[],recent:[]}] }
// Chart coordinates: flips on a log axis (1 to 10,000), share of heads from 0 to 100%.
const cx = n => 40+390*Math.log10(n)/4
const cy = share => 190-1.8*share
const line = path => path.map(([n,share])=>cx(n).toFixed(1)+','+cy(share).toFixed(1)).join(' ')
// About 95% of runs stay within 50% ± 100/√n points.
const band = (()=>{
  const ns = Array.from({length:81},(_,i)=>10**(i/20))
  const edge = sign => ns.map(n=>[n,Math.min(100,Math.max(0,50+sign*100/Math.sqrt(n)))])
  return line([...edge(1),...edge(-1).reverse()])
})()
function step(n=1) {
  for(let i=0;i<n;i++){
    if(Math.abs(w.value)>10000) break
    w.value -= eta.value*2*(w.value-2.5)
    steps.value++
  }
}
function polynomial(x) {
  return train.reduce((sum,[xi,yi],i)=>sum+yi*train.reduce((prod,[xj],j)=>i===j?prod:prod*(x-xj)/(xi-xj),1),0)
}
const meanX = train.reduce((s,[x])=>s+x,0)/train.length
const meanY = train.reduce((s,[,y])=>s+y,0)/train.length
const fitSlope = train.reduce((s,[x,y])=>s+(x-meanX)*(y-meanY),0)/train.reduce((s,[x])=>s+(x-meanX)**2,0)
// Ridge regression: the same degree-4 curve with large weights penalised (inputs scaled by 1/3)
const lambdas = [0, 0.001, 0.01, 0.1, 1, 10, 100]
const lambdaStep = ref(0)
const ridge = computed(() => {
  const l = lambdas[lambdaStep.value], powers = [0,1,2,3,4], basis = (x,i) => (x/3)**i
  const A = powers.map(i => [...powers.map(j => train.reduce((s,[x])=>s+basis(x,i+j),0) + (i===j&&i ? l : 0)),
    train.reduce((s,[x,y])=>s+y*basis(x,i),0)])
  for(const c of powers) for(const r of powers) if(r!==c){ const f=A[r][c]/A[c][c]; A[r]=A[r].map((v,k)=>v-f*A[c][k]) }
  const weights = powers.map(i=>A[i][5]/A[i][i])
  return { l, size: weights.slice(1).reduce((s,v)=>s+v*v,0), f: x => weights.reduce((s,v,i)=>s+v*basis(x,i),0) }
})
const ridgeFit = x => ridge.value.f(x)
const fit = x => fitKind.value==='wiggly' ? polynomial(x) : fitKind.value==='flat' ? meanY : meanY+fitSlope*(x-meanX)
const score = computed(()=>xor.filter(([x,y,label])=>Number(Math.cos(angle.value*Math.PI/180)*x+Math.sin(angle.value*Math.PI/180)*y+offset.value>0)===label).length)
const blue = '#2563eb', orange = '#ea580c', green = '#059669'
const fixed = {fixed:true,highlight:false,withLabel:false}
const plotKinds = ['vector','dot','matrix','regression','gradient','generalization','regularise','xor','noise','sigmoid','mlp','gaussian','optim']
const axisNames = {
  dot:['first entry','second entry'], matrix:['x₁','x₂'],
  vector:['distance (km)','time (minutes)'], noise:['distance (km)','fare (NPR)'],
  regression:['distance (km)','fare (NPR)'], gradient:['slope w','loss L(w): lower is better'],
  sigmoid:['x: how good the offered fare is','probability rider accepts'], generalization:['input x','output y'], regularise:['input x','output y'],
  gaussian:['fare (NPR)','how likely'], optim:['parameter 1 (flat direction)','parameter 2 (steep direction)'],
  xor:['input x₁','input x₂'], mlp:['first coordinate','second coordinate']
}
const names = computed(()=>props.kind!=='mlp' ? axisNames[props.kind] : hidden.value ? ['h₁','h₂'] : ['x₁','x₂'])
const point = (x,y,color=blue,extra={}) => board.create('point',[x,y],{...fixed,size:4,strokeColor:color,fillColor:color,...extra})
const segment = (p1,p2,color=blue,extra={}) => board.create('segment',[p1,p2],{...fixed,strokeColor:color,strokeWidth:2,...extra})
const arrow = (p1,p2,color=blue) => board.create('arrow',[p1,p2],{...fixed,strokeColor:color,strokeWidth:3})
const graph = (f,min,max,color=green) => board.create('functiongraph',[f,min,max],{...fixed,strokeColor:color,strokeWidth:3})
const text = (x,y,t,color='#172554') => board.create('text',[x,y,t],{fixed:true,highlight:false,fontSize:13,strokeColor:color})
const drag = step => ({fixed:false,withLabel:true,snapToGrid:true,snapSizeX:step,snapSizeY:step,size:6})
function build(){
  if(!plotKinds.includes(props.kind)) return
  const bounds = {
    vector:[-1,65,10,-8],dot:[-12,24,32,-12],matrix:[-4,3.5,4,-3.5],noise:[-0.8,320,10,-30],
    sigmoid:[-4,1.35,4,-0.3],mlp:[-2,2.8,3,-2],regression:[-0.8,280,10,-30],gradient:[-5,30,8,-4],
    generalization:[-4,5,4,-5],regularise:[-4,5,4,-5],xor:[-3,2.5,3,-2.5],gaussian:[88,0.09,212,-0.014],optim:[-11,4,5,-4]
  }
  board = JXG.JSXGraph.initBoard(host.value,{
    boundingbox:bounds[props.kind],axis:props.kind!=='gaussian',showCopyright:false,showNavigation:false,
    pan:{enabled:false},zoom:{enabled:false},keepaspectratio:['dot','matrix','xor','mlp'].includes(props.kind)
  })
  board.suspendUpdate()
  if(props.kind==='vector'){
    const o=point(0,0,'#64748b',{visible:false})
    const u=point(7,20,blue,{...drag(1),snapSizeY:5,name:'x (your ride)'})
    arrow(o,u)
    const refresh=()=>{ ride.value=[u.X(),u.Y()] }
    u.on('drag',refresh); u.on('up',refresh)
  }
  if(props.kind==='dot'){
    const o=point(0,0,'#64748b',{visible:false})
    const u=point(25,0.5,blue,{...drag(0.5),name:'w'})
    const v=point(7,20,orange,{...drag(0.5),name:'x'})
    arrow(o,u); arrow(o,v,orange)
    const refresh=()=>{ pair.value=[u.X(),u.Y(),v.X(),v.Y()] }
    for(const q of [u,v]){ q.on('drag',refresh); q.on('up',refresh) }
  }
  if(props.kind==='matrix'){
    const corners=[[-1,-1],[1,-1],[1,1],[-1,1]]
    const original=corners.map(([x,y])=>point(x,y,blue,{visible:false}))
    const transformed=corners.map(([x,y])=>point(()=>a.value*x+b.value*y,()=>c.value*y,green,{visible:false}))
    for(let i=0;i<4;i++){segment(original[i],original[(i+1)%4],blue,{dash:2});segment(transformed[i],transformed[(i+1)%4],green)}
    point(1,1,blue,{size:4})
    point(()=>a.value+b.value,()=>c.value,green,{size:5})
  }
  if(props.kind==='regression'){
    regression.forEach(([x,y])=>{
      const observed=point(x,y)
      const predicted=point(x,()=>slope.value*x+intercept.value,orange,{visible:false})
      segment(observed,predicted,orange,{dash:2})
    })
    point(6,202,blue,{size:8,fillOpacity:0})
    graph(x=>slope.value*x+intercept.value,0,10)
  }
  if(props.kind==='noise'){
    graph(x=>50+25*x,0,10)
    xs.forEach((x,i)=>point(x,()=>50+25*x+sigma.value*zs.value[i],blue,{size:3}))
  }
  if(props.kind==='sigmoid'){
    binary.forEach(([x,y])=>point(x,y,y?blue:orange,{size:5}))
    graph(prob,-4,4)
  }
  if(props.kind==='gradient'){
    graph(x=>(x-2.5)**2,-5,9)
    const y=()=>(w.value-2.5)**2, g=()=>2*(w.value-2.5)
    segment(point(()=>w.value-1,()=>y()-g(),orange,{visible:false}),point(()=>w.value+1,()=>y()+g(),orange,{visible:false}),orange,{dash:2})
    point(()=>w.value,y,orange,{size:6})
    point(2.5,0,green,{size:4}); text(2.7,-2,'best w = 2.5',green)
  }
  if(props.kind==='generalization'){
    train.forEach(([x,y])=>point(x,y))
    test.forEach(([x,y])=>point(x,y,orange,{face:'diamond'}))
    graph(fit,-4,4)
  }
  if(props.kind==='regularise'){
    train.forEach(([x,y])=>point(x,y))
    test.forEach(([x,y])=>point(x,y,orange,{face:'diamond'}))
    graph(ridgeFit,-4,4)
  }
  if(props.kind==='xor'){
    const nx=()=>Math.cos(angle.value*Math.PI/180), ny=()=>Math.sin(angle.value*Math.PI/180)
    const at=(t,d)=>point(()=>(d-offset.value)*nx()-t*ny(),()=>(d-offset.value)*ny()+t*nx(),green,{visible:false})
    const p1=at(-9,0), p2=at(9,0)
    board.create('polygon',[p1,p2,at(9,9),at(-9,9)],{...fixed,fillColor:blue,fillOpacity:0.13,borders:{visible:false},vertices:{visible:false}})
    segment(p1,p2,green,{strokeWidth:3})
    xor.forEach(([x,y,label])=>point(x,y,label?blue:orange,{size:7}))
  }
  if(props.kind==='mlp'){
    const tags={'-1,-1':[-0.95,-0.28],'1,1':[0.12,0.25],'-1,1':[-0.85,0.3],'1,-1':[0.12,-0.3]}
    xor.forEach(([x,y,label])=>{
      const px=()=>hidden.value?relu(x+y):x, py=()=>hidden.value?relu(-x-y):y
      point(px,py,label?blue:orange,{size:7})
      // After the hidden layer the dots move, so labels need different offsets there.
      const offsetFor = () => hidden.value && x===-1 && y===-1 ? [0.15,0.2] : tags[x+','+y]
      text(()=>px()+offsetFor()[0],()=>py()+offsetFor()[1],'('+x+', '+y+')')
    })
    const boundary=(k,visible)=>{
      const p=t=>point(()=>t,()=>k()-t,green,{visible:false})
      board.create('line',[p(0),p(1)],{...fixed,strokeColor:green,strokeWidth:3,visible})
    }
    boundary(()=>threshold.value,true)
    boundary(()=>-threshold.value,()=>!hidden.value)
  }
  if(props.kind==='gaussian'){
    board.create('axis',[[0,0],[1,0]])
    const band=(k,opacity)=>{
      const area=board.create('curve',[[],[]],{...fixed,strokeWidth:0,fillColor:blue,fillOpacity:opacity})
      area.updateDataArray=function(){
        const from=mu.value-k*sd.value, xsBand=Array.from({length:61},(_,i)=>from+i*k*sd.value/30)
        this.dataX=[from,...xsBand,mu.value+k*sd.value]
        this.dataY=[0,...xsBand.map(pdf),0]
      }
    }
    band(2,0.15); band(1,0.25)
    graph(pdf,90,210,blue)
  }
  if(props.kind==='optim'){
    for(const level of [0.05,0.4,2,6]) board.create('curve',[t=>Math.sqrt(200*level)*Math.cos(t),t=>Math.sqrt(level)*Math.sin(t),0,2*Math.PI],{...fixed,strokeColor:'#94a3b8',strokeWidth:1})
    point(0,0,'#0f1b3d',{size:4})
    for(const [key,color] of [['gd',orange],['momentum',blue],['adam',green]]){
      const trail=board.create('curve',[[],[]],{...fixed,strokeColor:color,strokeWidth:2})
      trail.updateDataArray=function(){ this.dataX=paths.value[key].map(q=>q[0]); this.dataY=paths.value[key].map(q=>q[1]) }
      point(()=>paths.value[key][optSteps.value][0],()=>paths.value[key][optSteps.value][1],color,{size:5})
    }
  }
  board.unsuspendUpdate()
}
onMounted(build)
// Put every control back to where the slide started, then redraw dragged points.
const firstNoise = zs.value
function reset() {
  a.value=1; b.value=0; c.value=1
  slope.value=10; intercept.value=20; sigma.value=10; zs.value=firstNoise
  logitW.value=0.5; logitB.value=0; hidden.value=false; threshold.value=1
  p.value=5; sensitivity.value=80; falsePositive.value=20
  fitKind.value='line'; lambdaStep.value=0; angle.value=20; offset.value=0
  mu.value=150; sd.value=10; ride.value=[7,20]; pair.value=[25,0.5,7,20]
  if(board){ JXG.JSXGraph.freeBoard(board); board=null; build() }
}
// Coin, gradient and optimiser demos have their own Reset button next to their step buttons.
const ownReset = ['coin','gradient','optim']
watch([a,b,c,slope,intercept,w,fitKind,lambdaStep,angle,offset,sigma,zs,logitW,logitB,hidden,threshold,mu,sd,optSteps],()=>board?.update())
onBeforeUnmount(()=>{if(board)JXG.JSXGraph.freeBoard(board)})
</script>

<template>
  <div class="experiment" :class="kind">
    <button v-if="plotKinds.includes(kind) && !ownReset.includes(kind)" class="reset" @click="reset()">↺ Reset</button>
    <template v-if="plotKinds.includes(kind)">
      <div class="axis-y">↑ {{ names[1] }}</div>
      <div ref="host" class="jxgbox plot" aria-label="Interactive mathematical plot"></div>
      <div class="axis-x">{{ names[0] }} →</div>
    </template>
    <template v-if="kind==='vector'">
      <p class="metric">x = ({{ ride[0] }}, {{ ride[1] }})</p>
      <p class="say">A ride of <b>{{ ride[0] }} km</b> taking <b>{{ ride[1] }} minutes</b>.</p>
      <p class="hint">Drag the blue point to describe another ride.</p>
    </template>
    <template v-if="kind==='dot'">
      <p class="metric">w · x = {{ n(pair[0]) }}×{{ n(pair[2]) }} + {{ n(pair[1]) }}×{{ n(pair[3]) }} = {{ r(dot) }}</p>
      <p class="say">Fare: w · x + b = {{ r(dot) }} + 40 = <b>NPR {{ r(dot+40) }}</b></p>
      <p class="say">{{ dot>0 ? 'Positive: the arrows point broadly the same way.' : dot<0 ? 'Negative: the arrows point broadly opposite ways.' : 'Zero: at right angles (or an arrow has no length).' }}</p>
      <p class="hint">Drag the ends of <b class="b">w</b> (weights) and <b class="o">x</b> (features).</p>
    </template>
    <template v-if="kind==='matrix'">
      <label>a: width <input v-model.number="a" type="range" min="-2" max="2" step=".1"> {{ a.toFixed(1) }}</label>
      <label>b: shear <input v-model.number="b" type="range" min="-2" max="2" step=".1"> {{ b.toFixed(1) }}</label>
      <label>c: height <input v-model.number="c" type="range" min="-2" max="2" step=".1"> {{ c.toFixed(1) }}</label>
      <p class="say">Corner <b class="b">(1, 1)</b> moves to (a+b, c) = <b class="g">({{ r(a+b) }}, {{ r(c) }})</b></p>
      <p class="hint">Blue dashed: before · green: after</p>
    </template>
    <template v-if="kind==='coin'">
      <div class="tally">
        <div><b class="b">{{ run.heads }}</b><span>heads</span></div>
        <div><b class="o">{{ run.tosses-run.heads }}</b><span>tails</span></div>
        <div><b>{{ run.tosses }}</b><span>flips</span></div>
        <div><b>{{ run.tosses ? (100*run.heads/run.tosses).toFixed(1)+'%' : '–' }}</b><span>share of heads</span></div>
      </div>
      <div class="recent" aria-label="Latest flips, newest on the right">
        <span v-if="!run.tosses" class="none">Flip a fair coin. Latest flips show here.</span>
        <i v-for="(face, i) in run.recent" :key="run.tosses-run.recent.length+i" :class="face">{{ face }}</i>
      </div>
      <svg class="chart" viewBox="0 0 440 224" role="img" aria-label="Share of heads against number of flips">
        <polygon :points="band" class="band" />
        <g v-for="share in [0,50,100]" :key="share">
          <line x1="40" x2="430" :y1="cy(share)" :y2="cy(share)" :class="share===50 ? 'truth' : 'grid'" />
          <text x="34" :y="cy(share)+4" text-anchor="end">{{ share }}%</text>
        </g>
        <text v-for="t in [1,10,100,1000,10000]" :key="t" :x="cx(t)" y="206" :text-anchor="t===10000?'end':'middle'">{{ t }}</text>
        <text x="235" y="220" text-anchor="middle">number of flips</text>
        <template v-for="(r_, i) in runs" :key="i">
          <polyline :points="line(r_.path)" :class="i===runs.length-1 ? 'now' : 'past'" />
        </template>
        <circle v-if="run.tosses" :cx="cx(run.tosses)" :cy="cy(100*run.heads/run.tosses)" r="4" class="dot-now" />
      </svg>
      <div class="controls"><button @click="toss(1)">Flip 1</button><button @click="toss(10)">Flip 10</button><button @click="toss(1000)">Flip 1000</button><button @click="newRun()">New run</button><button @click="clearRuns()">↺ Reset</button></div>
      <p class="hint"><b class="g">Dashed</b>: true chance, 50%. <b class="b">Line</b>: share of heads so far. <br>Shaded: where about 95% of runs stay.</p>
    </template>
    <template v-if="kind==='bayes'">
      <label><span class="name">Cancel rate<small>how often rides get cancelled</small></span><input v-model.number="p" type="range" min="0.1" max="50" step=".1"> {{p.toFixed(1)}}%</label>
      <label><span class="name">Still, if cancelling<small>cancelling riders who sit still</small></span><input v-model.number="sensitivity" type="range" min="0" max="100"> {{sensitivity}}%</label>
      <label><span class="name">Still, if coming<small>coming riders who sit still</small></span><input v-model.number="falsePositive" type="range" min="0" max="100"> {{falsePositive}}%</label>
      <p class="say">Out of 10,000 rides:</p>
      <p><b class="b">{{ Math.round(p*sensitivity) }}</b> sit still, then cancel<br/><b class="o">{{ Math.round((100-p)*falsePositive) }}</b> sit still, but come</p>
      <div class="bar"><span :style="{width:posteriorWidth}"></span></div>
      <p class="metric">{{posterior===null?'Nobody sits still':'Cancel, given still: '+posterior.toFixed(1)+'%'}}</p>
      <p class="hint">The blue part of the bar is the share of still riders who really cancel.</p>
      <div class="controls"><button @click="reset()">↺ Reset</button></div>
    </template>
    <template v-if="kind==='gaussian'">
      <label>μ: mean <input v-model.number="mu" type="range" min="120" max="180" step="5"> {{mu}}</label>
      <label>σ: spread <input v-model.number="sd" type="range" min="5" max="25" step="1"> {{sd}}</label>
      <p class="say">About <b class="b">68%</b> of fares: NPR {{mu-sd}} to {{mu+sd}} (dark)</p>
      <p class="say">About <b class="b">95%</b> of fares: NPR {{mu-2*sd}} to {{mu+2*sd}} (dark + light)</p>
    </template>
    <template v-if="kind==='optim'">
      <div class="controls"><button @click="optSteps=Math.min(optSteps+1,100)">1 step</button><button @click="optSteps=Math.min(optSteps+10,100)">10 steps</button><button @click="optSteps=0">Reset</button></div>
      <p class="metric">After {{optSteps}} steps, loss:</p>
      <p class="say"><b class="o">Gradient descent {{lossNow('gd')}}</b> · <b class="b">Momentum {{lossNow('momentum')}}</b> · <b class="g">Adam {{lossNow('adam')}}</b></p>
      <p class="hint">Rings: equal loss. Black dot: the minimum.<br>Toy valley; the ranking can differ on other problems.</p>
    </template>
    <template v-if="kind==='regression'">
      <label>w: weight <input v-model.number="slope" type="range" min="0" max="40" step=".1"> {{slope.toFixed(1)}}</label>
      <label>b: bias <input v-model.number="intercept" type="range" min="0" max="80" step=".1"> {{intercept.toFixed(1)}}</label>
      <p class="metric">Mean squared error: {{mse.toFixed(2)}}</p>
      <p class="say">Circled ride: predicted {{(slope*6+intercept).toFixed(1)}}, actual 202, error {{(202-slope*6-intercept).toFixed(1)}}</p>
      <p class="hint"><b class="b">Dots</b>: rides · <b class="g">line</b>: your model · <b class="o">dashes</b>: errors</p>
    </template>
    <template v-if="kind==='noise'">
      <label>σ: noise <input v-model.number="sigma" type="range" min="0" max="25" step="1"> {{sigma}}</label>
      <div class="controls"><button @click="resample()">Take 30 new rides</button></div>
      <p class="metric">Mean squared error: {{noiseMse.toFixed(2)}}</p>
      <p class="say">Even the <b class="g">true rule</b> has error. Expected MSE is σ² = {{(sigma**2).toFixed(2)}}.</p>
      <p class="hint"><b class="g">Line</b>: true rule: fare = NPR 50 + 25 × km · <b class="b">dots</b>: actual fares</p>
    </template>
    <template v-if="kind==='sigmoid'">
      <label>w: weight <input v-model.number="logitW" type="range" min="-2" max="6" step=".1"> {{logitW.toFixed(1)}}</label>
      <label>b: bias <input v-model.number="logitB" type="range" min="-4" max="4" step=".1"> {{logitB.toFixed(1)}}</label>
      <p class="metric">Cross-entropy loss: {{crossEntropy.toFixed(3)}}</p>
      <p class="say">At x = 1 the model says <b class="g">{{ (100*prob(1)).toFixed(0) }}%</b> chance the rider accepts.</p>
      <p class="hint"><b class="b">Blue</b>: accepted (1) · <b class="o">orange</b>: declined (0) · <b class="g">curve</b>: model</p>
    </template>
    <template v-if="kind==='gradient'">
      <label>η: step size <input v-model.number="eta" type="range" min=".05" max="1.25" step=".05"> {{eta.toFixed(2)}}</label>
      <div class="controls"><button @click="step()">1 step</button><button @click="step(10)">10 steps</button><button @click="w=-2;steps=0">Reset</button></div>
      <p class="metric">w = {{w.toFixed(2)}} · loss = {{((w-2.5)**2).toFixed(2)}}</p>
      <p class="say">Next w = {{w.toFixed(2)}} − {{eta.toFixed(2)}} × ({{(2*(w-2.5)).toFixed(2)}}) = <b>{{(w-eta*2*(w-2.5)).toFixed(2)}}</b></p>
      <p class="hint">{{steps}} steps taken. Dashed line: the slope (gradient) here. {{Math.abs(w-2.5)>5?'The point has left the plot!':''}}</p>
    </template>
    <template v-if="kind==='generalization'">
      <div class="controls"><button @click="fitKind='flat'" :aria-pressed="fitKind==='flat'">Flat</button><button @click="fitKind='line'" :aria-pressed="fitKind==='line'">Straight</button><button @click="fitKind='wiggly'" :aria-pressed="fitKind==='wiggly'">Wiggly</button></div>
      <p class="metric">Training error (MSE): {{meanError(train,fit).toFixed(2)}}</p>
      <p class="metric">Test error (MSE): {{meanError(test,fit).toFixed(2)}}</p>
      <p class="hint"><b class="b">Circles</b>: training data · <b class="o">diamonds</b>: test data · lower is better</p>
    </template>
    <template v-if="kind==='regularise'">
      <label>λ: strength <input v-model.number="lambdaStep" type="range" min="0" max="6" step="1"> {{ridge.l}}</label>
      <p class="metric">Test error: {{meanError(test,ridgeFit).toFixed(2)}}</p>
      <p class="say">Training error {{meanError(train,ridgeFit).toFixed(2)}} · size of weights θ₁²+θ₂²+… = <b>{{ridge.size.toFixed(1)}}</b></p>
    </template>
    <template v-if="kind==='xor'">
      <label>Line angle <input v-model.number="angle" type="range" min="0" max="360" step="5"> {{angle}}°</label>
      <label>Line offset <input v-model.number="offset" type="range" min="-2" max="2" step=".05"> {{offset.toFixed(2)}}</label>
      <p class="metric">{{score}} of 4 points correct</p>
      <p class="hint">Shaded side: model says “blue”.<br>Goal: both <b class="b">blue</b> dots shaded, both <b class="o">orange</b> dots not.</p>
    </template>
    <template v-if="kind==='mlp'">
      <div class="controls"><button @click="hidden=false" :aria-pressed="!hidden">1. Original inputs</button><button @click="hidden=true" :aria-pressed="hidden">2. After hidden layer</button></div>
      <label>t: threshold <input v-model.number="threshold" type="range" min="0" max="2.5" step=".1"> {{threshold.toFixed(1)}}</label>
      <p class="metric">{{mlpScore}} of 4 points correct</p>
      <p class="hint">{{ hidden ? 'Each dot moved to (h₁, h₂). Both orange dots now sit at (0, 0), so one line separates the colours.' : 'Labels are the inputs. Two parallel lines are needed here.' }}</p>
    </template>
  </div>
</template>

<style scoped>
.experiment { position:relative; font-size:14px; color:#172554; }
.experiment .reset { position:absolute; top:-4px; right:0; }
.experiment p { margin:3px 0; line-height:1.4; }
.plot { width:100%; height:188px; border:1px solid #cbd5e1; border-radius:8px; background:#fff; }
.axis-y, .axis-x { font-size:12px; font-weight:600; color:#475569; line-height:1.4; }
.axis-x { text-align:right; }
label { display:flex; align-items:center; gap:0.6rem; margin:2px 0; font-size:13px; }
label .name { width:190px; line-height:1.2; }
label .name small { display:block; font-size:11px; color:#64748b; }
input[type=range] { flex:1; min-width:70px; accent-color:#2563eb; }
.experiment .metric { font-weight:700; font-size:17px; margin:4px 0 2px; font-variant-numeric:tabular-nums; }
.say { font-size:14px; }
.hint { color:#475569; font-size:12.5px; }
.b { color:#2563eb; border:0; } .o { color:#ea580c; } .g { color:#059669; }
.controls { display:flex; gap:0.5rem; flex-wrap:wrap; margin:4px 0; }
button { border:1px solid #93c5fd; background:#eff6ff; border-radius:6px; padding:2px 10px; cursor:pointer; font-size:13px; }
button[aria-pressed=true] { background:#2563eb; color:white; }
.bar { position:relative; height:24px; border-radius:6px; overflow:hidden; background:#fed7aa; margin:8px 0; }
.bar span { display:block; height:100%; background:#2563eb; transition:width .15s; }
.tally { display:grid; grid-template-columns:repeat(4,1fr); gap:6px; }
.tally div { border:1px solid #e2e8f0; border-radius:8px; text-align:center; padding:2px 0; line-height:1.2; }
.tally b { display:block; font-size:20px; font-variant-numeric:tabular-nums; }
.tally span { font-size:11px; color:#475569; }
.recent { display:flex; justify-content:flex-end; gap:4px; height:22px; margin:5px 0 0; }
.recent i { width:22px; height:22px; border-radius:50%; color:white; font-style:normal; font-size:11px; font-weight:700; line-height:22px; text-align:center; }
.recent .H { background:#2563eb; } .recent .T { background:#ea580c; }
.recent i:last-child { outline:2px solid #0f1b3d; outline-offset:1px; }
.recent .none { margin-right:auto; font-size:12.5px; color:#475569; line-height:22px; }
.chart { width:100%; display:block; margin:4px 0; }
.chart text { font-size:11px; fill:#475569; }
.chart .grid { stroke:#e2e8f0; }
.chart .truth { stroke:#059669; stroke-width:2; stroke-dasharray:6 4; }
.chart .band { fill:#059669; opacity:.12; }
.chart polyline { fill:none; }
.chart .past { stroke:#94a3b8; stroke-width:1.2; }
.chart .now { stroke:#2563eb; stroke-width:2.2; }
.chart .dot-now { fill:#2563eb; }
</style>

<style scoped>
/* The regularisation plot shares its slide with other content */
.regularise .plot { height:140px; }
.regularise .axis-y, .regularise .axis-x { display:none; }
.experiment.regularise .reset { top:4px; right:4px; z-index:2; }
</style>
