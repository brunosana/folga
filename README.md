<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<title>CALMA AÍ PAI</title>
<meta name="claude:search" content="Contagem regressiva em tempo real até 28 de dezembro, mostrando dias, horas, minutos e segundos restantes. Página simples de timer, countdown ou cronômetro regressivo, com visual escuro e números grandes.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px);
  padding-bottom:env(safe-area-inset-bottom,0px);
  --bg:#f3efe6; --surface:#fffdf8; --ink:#1d2a2e; --muted:#5c6b6f; --accent:#0f6b6e; --line:#d8d2c3;
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){--bg:#999;--surface:#152427;--ink:#eef3f1;--muted:#9bb0b2;--accent:#5fd0c9;--line:#25393c;color-scheme:dark}
}
:root[data-theme="dark"]{--bg:#999;--surface:#152427;--ink:#eef3f1;--muted:#9bb0b2;--accent:#5fd0c9;--line:#25393c;color-scheme:dark}
html{height:100%}
*,*::before,*::after{box-sizing:inherit}
body{
  margin:0;min-height:100%;background:var(--bg);color:var(--ink);
  font-family:"Fraunces",Georgia,"Times New Roman",serif;
  display:flex;align-items:center;justify-content:center;padding:24px;
}
main{width:100%;max-width:860px;text-align:center}
h1{font-weight:400;font-size:clamp(1.2rem,3.5vw,1.6rem);margin:0 0 6px;color:var(--muted)}
.date{font-size:clamp(2rem,7vw,3.4rem);font-weight:600;margin:0 0 36px;letter-spacing:-.01em}
.grid{display:grid;grid-template-columns:repeat(4,1fr);gap:clamp(8px,2vw,18px)}
.cell{background:var(--surface);border:1px solid var(--line);border-radius:6px;padding:clamp(14px,4vw,34px) 4px}
.num{display:block;font-size:clamp(2.2rem,10vw,5.2rem);font-weight:600;line-height:1;font-variant-numeric:tabular-nums;color:var(--accent)}
.lab{display:block;margin-top:10px;font-size:clamp(.8rem,2.4vw,1.05rem);color:var(--muted)}
#msg{margin-top:32px;font-size:1.2rem;color:var(--muted);min-height:1.5em}
</style>
</head>
<body>
<main>
<img src="CALMA_AI_PAI.png" alt="CALMA AI PAI" width="1000px" />
<div style="display: flex; justify-content: center; align-items: center;">
    <img src="GIF.gif" alt="Eu" width="300px" />
</div>
<img src="VOLTO_EM.png" alt="VOLTO EM" width="800px" />
  <div class="grid" role="timer" aria-live="off">
    <div class="cell"><span class="num" id="d">00</span><span class="lab">dias</span></div>
    <div class="cell"><span class="num" id="h">00</span><span class="lab">horas</span></div>
    <div class="cell"><span class="num" id="m">00</span><span class="lab">minutos</span></div>
    <div class="cell"><span class="num" id="s">00</span><span class="lab">segundos</span></div>
  </div>
    <img src="SAUDADES.png" alt="SAUDADES" width="800px" style="margin-top: 50px;"/>

    <div>
        <video muted controls loop style="width: 100%; max-width: 800px; margin-top: 20px;">
            <source src="highlights/01.mp4" type="video/mp4" />
            Seu navegador não suporta o elemento de vídeo.
        </video>
        <video muted controls loop style="width: 100%; max-width: 800px; margin-top: 20px;">
            <source src="highlights/02.mp4" type="video/mp4" />
            Seu navegador não suporta o elemento de vídeo.
        </video>
        <video muted controls loop style="width: 100%; max-width: 800px; margin-top: 20px;">
            <source src="highlights/03.mp4" type="video/mp4" />
            Seu navegador não suporta o elemento de vídeo.
        </video>
        <video muted controls loop style="width: 100%; max-width: 800px; margin-top: 20px;">
            <source src="highlights/05.mp4" type="video/mp4" />
            Seu navegador não suporta o elemento de vídeo.
        </video>
        <img src="BASKA.png" alt="BASKA" width="800px" />
        <video muted controls loop style="width: 100%; max-width: 800px; margin-top: 20px;">
            <source src="highlights/04.mp4" type="video/mp4" />
            Seu navegador não suporta o elemento de vídeo.
        </video>
    </div>
</main>
<script>
(function(){
  // Alvo: 28/12 às 00:00 (horário local). Se já passou neste ano, usa o próximo ano.
  var now = new Date();
  var year = now.getFullYear();
  var target = new Date(year, 11, 28, 0, 0, 0);
  if (now > target) target = new Date(year + 1, 11, 28, 0, 0, 0);

  var el = {d:document.getElementById('d'),h:document.getElementById('h'),m:document.getElementById('m'),s:document.getElementById('s')};
  var msg = document.getElementById('msg');
  var pad = function(n){return String(n).padStart(2,'0')};

  function tick(){
    var diff = target - new Date();
    if (diff <= 0){
      el.d.textContent=el.h.textContent=el.m.textContent=el.s.textContent='00';
      msg.textContent='Chegou o dia 28/12!';
      clearInterval(timer);
      return;
    }
    var t = Math.floor(diff/1000);
    el.d.textContent = pad(Math.floor(t/86400));
    el.h.textContent = pad(Math.floor(t%86400/3600));
    el.m.textContent = pad(Math.floor(t%3600/60));
    el.s.textContent = pad(t%60);
  }
  var timer = setInterval(tick,1000);
  tick();
})();
</script>
</body>
</html>
