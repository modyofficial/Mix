# Mix
My portfolio
<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><title>MIX ♠️ — The Digital Mind</title>
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&family=Noto+Sans+Arabic:wght@400;600&display=swap" rel="stylesheet">
<style>
:root{--bg:#000;--ink:#f5f5f7;--mute:#86868b;--lbg:#f5f5f7;--link:#1d1d1f;--lmute:#6e6e73;--acc:#bf5af2;--card:#fff;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--lbg:#1c1c1e;--link:#f5f5f7;--lmute:#a1a1a6;--card:#2c2c2e}}
html{scroll-behavior:smooth;scroll-padding-top:56px;background:#000}
*{box-sizing:border-box;margin:0}
body{background:#000;color:var(--ink);font:400 17px/1.5 Inter,-apple-system,"SF Pro Text","Segoe UI",sans-serif;-webkit-font-smoothing:antialiased;overflow-x:hidden}
:lang(ar),.ar{font-family:"Noto Sans Arabic",Inter,sans-serif}
body::before{content:"";position:fixed;inset:0 0 auto;height:env(safe-area-inset-top,0px);background:#000;z-index:60}
nav{position:fixed;top:env(safe-area-inset-top,0px);left:0;right:0;height:48px;z-index:50;display:flex;align-items:center;justify-content:space-between;padding:0 max(22px,5vw);background:rgba(0,0,0,.72);backdrop-filter:saturate(180%) blur(20px);-webkit-backdrop-filter:saturate(180%) blur(20px);font-size:13px}
nav b{font-weight:600;letter-spacing:.02em;font-size:15px}
nav div{display:flex;gap:26px}nav a{color:#d2d2d7;text-decoration:none;transition:color .2s}nav a:hover{color:#fff}
@media(max-width:640px){nav div a:nth-child(n+4){display:none}nav div{gap:16px}}
section{position:relative;padding:120px max(22px,6vw)}
.wrap{max-width:1080px;margin:0 auto}
.light{background:var(--lbg);color:var(--link)}.light .m{color:var(--lmute)}.m{color:var(--mute)}
h1,h2,h3{letter-spacing:-.035em;line-height:1.04;font-weight:700}
h1{font-size:clamp(46px,9vw,112px);font-weight:800}
h2{font-size:clamp(36px,6vw,72px)}
h3{font-size:24px;letter-spacing:-.02em;line-height:1.15}
.lead{font-size:clamp(19px,2.4vw,28px);line-height:1.3;letter-spacing:-.015em;font-weight:600}
.grad{background:linear-gradient(90deg,#bf5af2,#5e9bff 60%,#64d2ff);-webkit-background-clip:text;background-clip:text;color:transparent}
/* hero */
#hero{padding:0;height:240vh}
.stick{position:sticky;top:0;height:100vh;overflow:hidden;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:64px 22px 0}
.stick .tag{font-size:clamp(17px,2vw,24px);font-weight:600;color:#bf5af2;margin-bottom:12px}
#hero h1{will-change:transform,opacity}
#hero .sub{margin-top:14px;color:var(--mute);font-size:clamp(16px,2vw,22px);max-width:640px}
.portrait{margin-top:28px;width:min(360px,70vw);aspect-ratio:3/4;border-radius:28px;overflow:hidden;will-change:transform;box-shadow:0 30px 90px rgba(120,60,255,.28)}
.portrait img{width:100%;height:100%;object-fit:cover;display:block}
/* statement */
#statement{font-size:clamp(28px,5vw,60px);line-height:1.12;letter-spacing:-.03em;font-weight:700}
#statement span{color:var(--lmute);opacity:.3;transition:opacity .25s,color .25s}#statement span.on{opacity:1;color:var(--link)}
.facts{display:flex;flex-wrap:wrap;gap:40px;margin-top:64px;font-size:15px}.facts div{min-width:140px}.facts b{display:block;font-size:20px;letter-spacing:-.01em}
/* full-bleed */
.bleed{position:relative;height:90vh;min-height:520px;overflow:hidden;display:flex;align-items:flex-end;padding:0 max(22px,6vw) 72px}
.bleed img{position:absolute;inset:-8% 0;width:100%;height:116%;object-fit:cover;will-change:transform}
.bleed::after{content:"";position:absolute;inset:0;background:linear-gradient(180deg,rgba(0,0,0,0) 30%,rgba(0,0,0,.82))}
.bleed .wrap{position:relative;z-index:2;width:100%}
.bleed.side img{object-position:70% 35%}
/* pills */
.pills{display:flex;flex-wrap:wrap;gap:12px;margin-top:40px}
.pills span{padding:12px 20px;border-radius:999px;background:#1d1d1f;font-size:16px;font-weight:600;transition:background .25s,transform .25s}
.pills span:hover{background:#2c2c2e;transform:scale(1.04)}
/* projects */
.rail{display:flex;gap:20px;overflow-x:auto;scroll-snap-type:x mandatory;padding:48px max(22px,6vw) 24px;margin:0 calc(-1*max(22px,6vw));scrollbar-width:none}
.rail::-webkit-scrollbar{display:none}
.card{flex:0 0 min(380px,82vw);min-height:440px;scroll-snap-align:center;background:var(--card);border-radius:28px;padding:36px 30px;display:flex;flex-direction:column;box-shadow:0 2px 24px rgba(0,0,0,.06);transition:transform .35s cubic-bezier(.2,.8,.2,1)}
.card:hover{transform:translateY(-8px)}
.card svg{width:44px;height:44px;stroke:var(--acc);fill:none;stroke-width:1.25;stroke-linecap:round;stroke-linejoin:round;margin-bottom:auto}
.card h3{margin:40px 0 12px}.card p{font-size:16px;color:var(--lmute)}.card small{margin-top:18px;font-size:13px;font-weight:600;color:var(--link)}
/* approach */
.rows{margin-top:64px}.row{padding:34px 0;border-top:1px solid #2c2c2e;font-size:clamp(26px,4.4vw,52px);font-weight:700;letter-spacing:-.03em;line-height:1.08}
.row span{color:#6e6e73;transition:color .3s}.row:hover span{color:#fff}
/* two col */
.two{display:grid;grid-template-columns:1fr 1fr;gap:20px;margin-top:56px}
.two figure{border-radius:28px;overflow:hidden;aspect-ratio:4/5}.two img{width:100%;height:100%;object-fit:cover;display:block;transition:transform .8s cubic-bezier(.2,.8,.2,1)}.two figure:hover img{transform:scale(1.05)}
.list{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:14px 40px;margin-top:48px;font-size:19px;font-weight:600;letter-spacing:-.01em}
.list div{padding:16px 0;border-top:1px solid #d2d2d7}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]) .list div{border-color:#3a3a3c}}
@media(max-width:700px){.two{grid-template-columns:1fr}section{padding:84px 22px}}
/* connect */
.btns{display:flex;flex-wrap:wrap;gap:14px;margin-top:44px}
.btn{display:inline-flex;align-items:center;gap:10px;padding:14px 26px;border-radius:999px;background:#f5f5f7;color:#000;text-decoration:none;font-weight:600;font-size:16px;transition:transform .25s,background .25s}
.btn:hover{transform:scale(1.05);background:#fff}.btn svg{width:18px;height:18px;stroke:#000;fill:none;stroke-width:1.6;stroke-linecap:round;stroke-linejoin:round}
footer{padding:40px max(22px,6vw);font-size:13px;color:var(--mute);border-top:1px solid #1d1d1f;display:flex;justify-content:space-between;flex-wrap:wrap;gap:8px}
a:focus-visible,.card:focus-visible{outline:2px solid var(--acc);outline-offset:3px}
@media(prefers-reduced-motion:reduce){html{scroll-behavior:auto}*{transition:none!important}}

html,body{overscroll-behavior-y:none}
#bar{position:fixed;top:0;left:0;right:0;height:3px;z-index:70;background:linear-gradient(90deg,#bf5af2,#64d2ff);transform:scaleX(0);transform-origin:0 50%}
#cur,#glow{position:fixed;left:0;top:0;pointer-events:none;border-radius:50%;z-index:200}
#cur{width:16px;height:16px;background:#fff;mix-blend-mode:difference;transition:width .25s,height .25s}
#cur.h{width:64px;height:64px}
#glow{width:560px;height:560px;z-index:45;background:radial-gradient(closest-side,rgba(191,90,242,.18),transparent);mix-blend-mode:screen}
