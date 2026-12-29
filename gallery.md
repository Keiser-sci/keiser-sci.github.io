---
layout: default
title: "Gallery | Ludovic Keiser"
description: "Films, image sequences and experiments on droplets, interfacial instabilities and embolism in leaves and microfluidic networks."
published: false
permalink: /gallery/
---

<style>
#flow{color:#102f45;font:16px/1.5 system-ui,sans-serif;max-width:1180px;margin:auto;padding:16px 0}
#flow *{box-sizing:border-box}
#flow .top,#flow .filters,#flow .toolbar,#flow .controls,#flow .links{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
#flow .top{justify-content:space-between;align-items:end;margin-bottom:26px;gap:20px}
#flow small{font:bold 11px system-ui;text-transform:uppercase;letter-spacing:2px;color:#056da4}
#flow h2{font:normal clamp(36px,5vw,58px)/1.1 Georgia,serif;letter-spacing:-1.6px;color:inherit;margin:7px 0 0}
#flow button{background:none;color:inherit;font:inherit;cursor:pointer;border:none;padding:0}
#flow button:focus-visible{outline:3px solid #20ade7;outline-offset:3px}
#flow .filters button,#flow .controls button,#flow .toolbar button{font:600 13px system-ui;padding:9px 14px;border:1px solid #8797a680;border-radius:30px}
#flow button[aria-pressed=true],#flow .filters button:hover{background:#102f45;color:white}
#flow .tiles{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:32px 20px}
#flow .tile{text-align:left;min-width:0}
#flow .cover{display:block;position:relative;overflow:hidden;border-radius:8px;aspect-ratio:1.55;background:#edf2f4}
#flow .badge{position:absolute;left:12px;bottom:12px;background:#081926e8;color:white;border-radius:4px;padding:5px 9px;font:600 12px system-ui}
#flow .name{display:flex;justify-content:space-between;align-items:center;font:22px Georgia;margin-top:12px}
#flow .name:after{content:'↗';font:19px system-ui;color:#0675ac}
#flow .tile:hover{color:#0077ac}
#flow dialog{width:min(920px,96vw);max-width:96vw;max-height:94dvh;padding:0;border:0;border-radius:13px;background:#102533;color:white;overscroll-behavior:contain}
#flow dialog::backdrop{background:#031321dc}
body:has(#flow dialog[open]){overflow:hidden}
#flow .toolbar{padding:10px 14px;font-size:14px;position:sticky;top:0;background:#102533;z-index:1}
#flow .toolbar button{font-size:18px;padding:6px 13px}
#flow .toolbar button:last-child{margin-left:auto}
#flow .stage{height:min(51dvh,54vw);background:#040a0f;touch-action:pan-y}
#flow .stage iframe{width:100%;height:100%;border:0}
#flow .controls{justify-content:center;padding:10px 8px 0;font-size:13px}
#flow .controls:empty{display:none}
#flow .controls button[aria-pressed=true],#flow dialog button:hover{background:#c1efff;color:#102533}
#flow .info{padding:18px 5% 25px}
#flow h3{margin:0 0 7px;font:28px Georgia;color:white}
#flow .caption{color:#dfebf1;max-width:44rem}
#flow .links{margin-top:13px;gap:18px}
#flow a{color:#83dcff;font-size:14px;text-decoration:underline}
@media(max-width:940px){#flow .tiles{grid-template-columns:repeat(2,minmax(0,1fr))}}
@media(max-width:580px){#flow .tiles{grid-template-columns:1fr;gap:24px}#flow .filters{gap:5px}#flow .filters button{padding:8px 10px}#flow .stage{height:35dvh}#flow .stage:has(iframe){height:54vw}#flow .info{font-size:15px}}
#flow .cover img,#flow .stage img,#flow .stage video{display:block;width:100%;height:100%;object-fit:contain}
#flow .cover img{object-fit:cover}
#flow .cover img.leaf{width:205%;height:auto;max-width:none;transform:translateY(-9%)}
#flow .stage.fern{overflow:hidden;height:auto;aspect-ratio:960/358}
#flow .stage.fern img{height:auto}
#flow .stage a{display:block;position:relative;height:100%}
#flow .stage strong{position:absolute;bottom:7%;left:50%;transform:translateX(-50%);white-space:nowrap;background:#092339ed;padding:10px 18px;border-radius:20px;color:white}
#flow .controls small{width:100%;text-align:center;letter-spacing:0;text-transform:none;color:#b1cad9;font-weight:400}

#flow .stage.fern img{width:100%;max-width:none;align-self:start} #flow .stage:has(iframe) iframe{height:100%;aspect-ratio:auto} #flow .controls button{min-width:36px}
</style>
<section id="flow">
  <div class="top"><div><small>Ludovic Keiser &nbsp; / &nbsp; Gallery</small><h2>Fluids in motion</h2></div><div class="filters" role="group" aria-label="Filter gallery"></div></div>
  <div class="tiles"></div>
  <dialog aria-labelledby="ftitle">
    <div class="toolbar"><button aria-label="Previous work">←</button><span aria-live="polite"></span><button aria-label="Next work">→</button><button aria-label="Close">✕</button></div>
    <div class="stage"></div>
    <div class="controls"></div>
    <div class="info"><h3 id="ftitle"></h3><div class="caption"></div><div class="links"></div></div>
  </dialog>
  <noscript>Watch <a href="https://youtu.be/DgA5ZKRR0vM">Marangoni bursting</a> and <a href="https://youtu.be/xzqeVXSBCgE">Helical drainage</a> on YouTube.</noscript>
</section>
<script>
(()=>{
const root=document.querySelector('#flow'), q=s=>root.querySelector(s)
const asset=f=>window.galleryFiles?.[f]||'/images/gallery/'+f
const works=[
{title:'Marangoni bursting',film:'DgA5ZKRR0vM',frames:['11.png','12.png','13.png','14.png','15.png','16.png'],poster:3,
text:'A drop of water and alcohol spreads on oil. Alcohol evaporates faster near the edge, creating a surface tension gradient that drives the flow. Watch the rim break into hundreds of tiny drops.',
ref:'Keiser et al. · Physical Review Letters (2017)',pdf:'Keiser2017_PRL'},
{title:'Washing wedges',frames:['w0.png','w1.png','w2.png','w3.png','w4.png'],poster:3,
text:'Blue soapy water enters the narrow end of a wedge between glass plates. The clear oil grows fingers that pinch off into drops and move towards the wider gap. The exchange takes about ten minutes.',
ref:'Keiser et al. · Journal of Fluid Mechanics (2016), Fig. 2a',pdf:'Keiser2016_JFM'},
{title:'Helical drainage',film:'xzqeVXSBCgE',frames:['xzqeVXSBCgE.jpg'],
text:'A liquid film draining down a vertical fibre often forms a string of beads. When the fibre sits off centre in the coating, a wave can wind around it. Follow the rotating cross-section on the right.',
ref:'Eghbali et al. · Journal of Fluid Mechanics (2022)',pdf:'Eghbali2022_JFM'},
{title:'Embolism in a fern',frames:['embolism.png'],crop:true,
text:'In an Adiantum leaf, gas blocks the flow of water through the veins. The map records eight hours of embolism events, from blue to red. Leaf data courtesy of T. Brodribb et al.',
ref:'Keiser et al. · Journal of the Royal Society Interface (2024), Fig. 1',pdf:'Keiser2024_JRSI'},
{title:'Drops on a liquid film',frames:['18.jpg'],
text:'What sets the speed of a drop sliding over a lubricant? A ridge of oil forms around the drop. The flow in this ridge contributes to the resistance to motion.',
ref:'A. Keiser et al. · Soft Matter (2017), cover image',pdf:'Keiser2017_Soft_Matter'},
{title:'Air in a model leaf',frames:['9.jpg','8.jpg','7.jpg'],poster:2,
text:'A network of soft channels mimics the veins of a leaf. Air appears white as it spreads through the network. Compare the branches that fill early with those that remain dark.',
ref:'Gauci et al. · Interface Focus (2025), Fig. 5C',pdf:'Gauci2025_InterfaceFocus'}]
const kind=w=>w.film||w.mp4?'Film':w.frames.length>1?'Sequence':'Image'
const dlg=q('dialog'),stage=q('.stage'),ctrl=q('.controls'),grid=q('.tiles'),bar=q('.toolbar'),reduced=matchMedia('(prefers-reduced-motion: reduce)')
let list,index,loop,hover,frame
function button(parent,label,fn){
 const b=document.createElement('button');b.type='button';b.textContent=label;b.onclick=fn;parent.append(b);return b
}
function show(img,w,i){
 img.src=asset(w.frames[i]);img.alt=w.title
 if(w.crop)img.className='leaf'
}
function filter(f){
 clearInterval(hover)
 for(const b of q('.filters').children)b.setAttribute('aria-pressed',b.textContent===f)
 list=works.filter(w=>f==='All'||kind(w)+'s'===f);grid.replaceChildren()
 list.forEach((w,i)=>{
 const b=button(grid,'',()=>{clearInterval(hover);index=i;dlg.showModal();openWork()})
 b.className='tile'
 b.innerHTML='<span class="cover"><img alt=""><span class="badge"></span></span><span class="name"></span>'
 b.querySelector('.name').textContent=w.title
 b.querySelector('.badge').textContent=({Film:'▶︎  Film',Image:'◇  Image',Sequence:'▤  Sequence'})[kind(w)]
 const img=b.querySelector('img'),reset=()=>{show(img,w,w.poster||0);img.alt=''}
 reset()
 b.onpointerenter=e=>{
 if(e.pointerType==='touch'||reduced.matches||dlg.open)return
 clearInterval(hover)
 if(w.frames.length>1){let j=0;hover=setInterval(()=>{img.src=asset(w.frames[j++%w.frames.length])},700)}
 }
 b.onpointerleave=()=>{clearInterval(hover);reset()}
 })
}
function link(label,url){const a=document.createElement('a');a.textContent=label+' ↗';a.href=url;a.target='_blank';a.rel='noopener noreferrer';q('.links').append(a)}
function clean(){clearInterval(loop);loop=null;stage.replaceChildren();ctrl.replaceChildren()}
function openWork(){
 clean();dlg.scrollTop=0
 const w=list[index],n=w.frames.length
 bar.querySelector('span').textContent=(index+1)+' / '+list.length
 q('#ftitle').textContent=w.title;q('.caption').textContent=w.text;q('.links').replaceChildren()
 link(w.ref,'https://keiser-sci.github.io/publications/'+w.pdf+'.pdf')
 if(w.film)link('Watch on YouTube','https://youtu.be/'+w.film)
 function film(){
 clean()
 if(w.mp4){const v=document.createElement('video');v.src=asset(w.mp4);v.controls=v.playsInline=true;stage.append(v)}
 else if(location.protocol==='file:'){
 const a=document.createElement('a');a.href='https://youtu.be/'+w.film;a.target='_blank';a.rel='noopener noreferrer';a.innerHTML='<img alt=""><strong>▶︎ Watch on YouTube ↗</strong>';a.firstChild.src=asset(w.film+'.jpg');stage.append(a)
 }else{
 const v=document.createElement('iframe');v.src='https://www.youtube-nocookie.com/embed/'+w.film+'?playsinline=1';v.title=w.title;v.allowFullscreen=true;v.allow='encrypted-media; picture-in-picture';v.referrerPolicy='strict-origin-when-cross-origin';stage.append(v)}
 if(n>1)button(ctrl,'View sequence',sequence)
 }
 function sequence(){
 clean();const img=new Image();stage.append(img)
 if(w.crop)stage.classList.add('fern')
 const select=i=>{frame=i;show(img,w,i);ctrl.querySelectorAll('.step').forEach((b,j)=>b.setAttribute('aria-pressed',i===j))}
 if(n>1){
 const stop=()=>{clearInterval(loop);loop=null;play.textContent='▶ Loop'}
 const play=button(ctrl,'▶ Loop',()=>{if(loop)return stop();play.textContent='Ⅱ Pause';loop=setInterval(()=>select((frame+1)%n),850)})
 w.frames.forEach((_,i)=>button(ctrl,i+1,()=>{stop();select(i)}).className='step')
 if(w.film||w.mp4)button(ctrl,'Film',film)
 const note=document.createElement('small');note.textContent='Selected frames · not to scale in time';ctrl.append(note)
 }
 select(0)
 }
 stage.classList.remove('fern')
 if(w.film||w.mp4)film();else sequence()
}
for(const f of ['All','Films','Sequences','Images'])button(q('.filters'),f,()=>filter(f))
filter('All')
const move=d=>{index=(index+d+list.length)%list.length;openWork()}
const [prev,next,close]=bar.querySelectorAll('button')
prev.onclick=()=>move(-1);next.onclick=()=>move(1);close.onclick=()=>dlg.close()
dlg.onclose=clean
dlg.onclick=e=>{if(e.target===dlg){const r=dlg.getBoundingClientRect();if(e.clientX<r.left||e.clientX>r.right||e.clientY<r.top||e.clientY>r.bottom)dlg.close()}}
dlg.onkeydown=e=>{if(e.key==='ArrowRight'||e.key==='ArrowLeft'){e.preventDefault();move(e.key==='ArrowRight'?1:-1)}}
let touch
dlg.addEventListener('touchstart',e=>touch=e.touches.length===1?e.touches[0]:null,{passive:true})
dlg.addEventListener('touchend',e=>{if(!touch)return;const t=e.changedTouches[0],x=t.clientX-touch.clientX;if(Math.abs(x)>55&&Math.abs(x)>2*Math.abs(t.clientY-touch.clientY))move(x<0?1:-1);touch=null},{passive:true})
})()

</script>
