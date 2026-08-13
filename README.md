[index.html](https://github.com/user-attachments/files/31029575/index.html)
# uma-palavra-para-voce<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Uma Palavra para Você</title>
<meta name="description" content="Receba uma palavra da Bíblia a cada acesso.">
<style>
*{box-sizing:border-box}body{margin:0;min-height:100vh;font-family:Georgia,serif;background:linear-gradient(135deg,#f5efe2,#fffaf0);color:#3c3022;display:flex;align-items:center;justify-content:center;padding:24px}
.card{width:min(720px,100%);background:rgba(255,255,255,.92);border-radius:24px;padding:42px 28px;box-shadow:0 18px 55px rgba(80,55,25,.16);text-align:center;border:1px solid #eadfc9}
.orn{font-size:30px;margin-bottom:8px}.tag{font:700 12px Arial,sans-serif;letter-spacing:2px;text-transform:uppercase;color:#8a6b39}
h1{font-size:clamp(32px,7vw,52px);margin:10px 0 8px}.intro{font:16px Arial,sans-serif;color:#6f6252;margin:0 auto 30px;line-height:1.6}
.verse{font-size:clamp(24px,5vw,36px);line-height:1.45;margin:25px auto 18px;max-width:620px}
.ref{font:700 16px Arial,sans-serif;color:#8a6b39}
.btn{margin-top:30px;border:0;border-radius:999px;padding:14px 24px;background:#8a6b39;color:#fff;font:700 15px Arial,sans-serif;cursor:pointer}
.btn:hover{opacity:.9}.foot{margin-top:25px;font:12px Arial,sans-serif;color:#988b79}
</style>
</head>
<body>
<main class="card">
<div class="orn">✦</div>
<div class="tag">Uma Palavra para Você</div>
<h1>Deus tem uma palavra para você.</h1>
<p class="intro">A cada acesso, uma passagem bíblica é escolhida para sua reflexão.</p>
<section aria-live="polite">
<div class="verse" id="verse"></div>
<div class="ref" id="ref"></div>
</section>
<button class="btn" onclick="newVerse()">Receber outra palavra</button>
<div class="foot">Que esta palavra alcance seu coração. 🙏</div>
</main>
<script>
const passages = [
["O Senhor é o meu pastor; nada me faltará.","Salmos 23:1"],
["Tudo posso naquele que me fortalece.","Filipenses 4:13"],
["Entrega o teu caminho ao Senhor; confia nele, e ele tudo fará.","Salmos 37:5"],
["Não temas, porque eu sou contigo; não te assombres, porque eu sou teu Deus.","Isaías 41:10"],
["O Senhor é a minha luz e a minha salvação; a quem temerei?","Salmos 27:1"],
["A minha graça te basta, porque o meu poder se aperfeiçoa na fraqueza.","2 Coríntios 12:9"],
["Confia no Senhor de todo o teu coração e não te estribes no teu próprio entendimento.","Provérbios 3:5"],
["Em tudo dai graças, porque esta é a vontade de Deus em Cristo Jesus para convosco.","1 Tessalonicenses 5:18"],
["Buscai primeiro o Reino de Deus e a sua justiça, e todas estas coisas vos serão acrescentadas.","Mateus 6:33"],
["Porque Deus não nos deu o espírito de temor, mas de fortaleza, de amor e de moderação.","2 Timóteo 1:7"],
["Lança o teu cuidado sobre o Senhor, e ele te susterá.","Salmos 55:22"],
["O Senhor pelejará por vós, e vós vos calareis.","Êxodo 14:14"],
["Alegrai-vos sempre no Senhor; outra vez digo: alegrai-vos.","Filipenses 4:4"],
["Perto está o Senhor dos que têm o coração quebrantado.","Salmos 34:18"],
["Seja forte e corajoso. Não tenha medo, nem fique apavorado, porque o Senhor, seu Deus, estará com você por onde você andar.","Josué 1:9"]
];
let last=-1;
function newVerse(){
  let i;
  do{i=Math.floor(Math.random()*passages.length)}while(passages.length>1&&i===last);
  last=i;
  document.getElementById("verse").textContent="“"+passages[i][0]+"”";
  document.getElementById("ref").textContent=passages[i][1];
}
newVerse();
</script>
</body>
</html>
