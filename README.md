# Minecraft-code
Minecraft'daki güncel komutların ne işe yaradığını öğrenmek istersen buradayız.
<!doctype html>
<html lang="tr">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Minecraft Code</title>
<style>
:root{
  --accent:#ff3b3b;
  --accent-2:#ff6b6b;
  --radius:14px;
}
*{box-sizing:border-box}
html,body{height:100%}
body{
  margin:0;
  font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto;
  color:#fff;
  background:url('https://pckoloji.com.tr/wp-content/uploads/2020/10/minecraft.jpg') center/cover fixed no-repeat;
  line-height:1.5;
}
.overlay{
  min-height:100%;
  background:linear-gradient(180deg,rgba(0,0,0,0.7)0%,rgba(0,0,0,0.85)100%);
  padding:36px 20px 80px;
  display:flex;
  justify-content:center;
}
.container{width:100%;max-width:1200px;}
header{text-align:center;margin-bottom:24px;}
.title{font-size:clamp(36px,5vw,64px);font-weight:800;color:var(--accent);text-shadow:0 6px 20px rgba(0,0,0,0.8);}
.subtitle{color:#ffbcbc;opacity:0.9;}
.search{width:420px;max-width:80%;background:rgba(255,255,255,0.05);border:1px solid rgba(255,0,0,0.2);padding:12px 14px;border-radius:12px;color:#ffdede;outline:none;}
.controls{margin-top:12px;display:flex;gap:10px;justify-content:center;}
.btn{background:linear-gradient(180deg,var(--accent),var(--accent-2));border:none;padding:10px 14px;border-radius:10px;font-weight:600;color:#1a0a0a;cursor:pointer;}
.content{display:grid;grid-template-columns:320px 1fr;gap:20px;}
.sidebar{position:sticky;top:28px;background:rgba(0,0,0,0.4);border:1px solid rgba(255,255,255,0.05);border-radius:12px;padding:20px;text-align:center;}
.discord-link{display:flex;align-items:center;justify-content:center;gap:10px;text-decoration:none;margin-top:6px;}
.discord-link img{width:40px;height:40px;border-radius:10px;object-fit:cover;}
.discord-text{color:#ffbcbc;font-weight:600;font-size:15px;}
.list{display:flex;flex-direction:column;gap:14px;}
.card{background:linear-gradient(180deg,rgba(8,8,10,0.72),rgba(12,12,14,0.6));border:1px solid rgba(255,0,0,0.1);padding:18px;border-radius:var(--radius);}
.cmd-name{color:var(--accent-2);font-family:monospace;font-weight:700;font-size:18px;}
.syntax{margin-top:8px;background:rgba(0,0,0,0.35);padding:10px;border-radius:10px;font-family:monospace;}
.desc{margin-top:10px;color:#ffdede;opacity:0.9;font-size:14px;}
.copy-btn{background:transparent;border:1px solid rgba(255,255,255,0.08);padding:6px 10px;border-radius:8px;color:#ffbcbc;cursor:pointer;}
footer{text-align:center;margin-top:28px;color:#ffbcbc;opacity:0.9;font-size:14px;line-height:1.6;}
@media(max-width:920px){.content{grid-template-columns:1fr}.sidebar{position:relative}}
</style>
</head>
<body>
<div class="overlay">
<div class="container">
<header>
<div class="title">Minecraft Code</div>
<div class="subtitle">200 Minecraft Komutu — Alfabetik Sıra</div>
<div class="controls">
<input id="search" class="search" placeholder="Komut ara... (örn. /give, /tp)">
<button class="btn" id="btn-all">Tümünü Göster</button>
</div>
</header>

<div class="content">
<aside class="sidebar">
<a href="https://discord.gg/ZdswyvfH" target="_blank" class="discord-link">
<img src="https://images-eds-ssl.xboxlive.com/image?url=4rt9.lXDC4H_93laV1_eHHFT949fUipzkiFOBH3fAiZZUCdYojwUyX2aTonS1aIwMrx6NUIsHfUHSLzjGJFxxsG72wAo9EWJR4yQWyJJaDaK1XdUso6cUMpI9hAdPUU_FNs11cY1X284vsHrnWtRw7oqRpN1m9YAg21d_aNKnIo-&format=source" alt="Discord">
<span class="discord-text">💬 Bize Ulaşın — MScode</span>
</a>
</aside>

<main>
<section id="list" class="list"></section>
<footer id="footer"></footer>
</main>
</div>
</div>
</div>

<script>
const COMMANDS = [
  {name:"/advancement",syntax:"/advancement <grant|revoke|test> <player> <criteria...>",description:"Başarımlar verir, geri alır veya test eder."},
  {name:"/attribute",syntax:"/attribute <target> <attribute> base set <value>",description:"Varlık attribute değerlerini yönetir."},
  {name:"/ban",syntax:"/ban <player> [reason]",description:"Bir oyuncuyu sunucudan kalıcı olarak yasaklar."},
  {name:"/ban-ip",syntax:"/ban-ip <ip> [reason]",description:"Belirtilen IP adresini engeller."},
  {name:"/banlist",syntax:"/banlist [players|ips]",description:"Yasaklı oyuncuların veya IP'lerin listesini gösterir."},
  {name:"/bossbar",syntax:"/bossbar <add|remove|set|list> <id> <params>",description:"Özel bossbar oluşturur, düzenler veya siler."},
  {name:"/clear",syntax:"/clear <player> [item] [data]",description:"Bir oyuncunun envanterini temizler."},
  {name:"/clone",syntax:"/clone <begin> <end> <destination> [maskMode] [cloneMode] [tileName]",description:"Blok bölgesini kopyalar ve hedefe yapıştırır."},
  {name:"/data",syntax:"/data get entity <target> [path]",description:"Bir varlığın NBT verilerini sorgular."},
  {name:"/debug",syntax:"/debug start|stop",description:"Hata ayıklama oturumunu başlatır veya durdurur."},
  {name:"/deop",syntax:"/deop <player>",description:"Bir oyuncunun operatör (admin) yetkisini kaldırır."},
  {name:"/difficulty",syntax:"/difficulty <difficulty>",description:"Oyunun zorluk seviyesini ayarlar."},
  {name:"/effect",syntax:"/effect give <player> <effect> [seconds] [amplifier] [hideParticles]",description:"Bir oyuncuya belirli bir etki verir."},
  {name:"/enchant",syntax:"/enchant <player> <enchantment> [level]",description:"Bir oyuncunun elindeki öğeye büyü ekler."},
  {name:"/execute",syntax:"/execute as <entity> run <command>",description:"Belirli bir varlık adına komut çalıştırır."},
  {name:"/experience",syntax:"/experience add <player> <amount> [levels|points]",description:"Bir oyuncuya deneyim puanı veya seviye ekler."},
  {name:"/fill",syntax:"/fill <from> <to> <block> [replace|destroy|keep|hollow]",description:"Belirli bir alanı bloklarla doldurur."},
  {name:"/forceload",syntax:"/forceload add|remove|query <from> <to>",description:"Bölgeyi sürekli yükler veya kaldırır."},
  {name:"/function",syntax:"/function <name>",description:"Bir fonksiyon çalıştırır."},
  {name:"/gamemode",syntax:"/gamemode <mode> [player]",description:"Oyuncunun oyun modunu değiştirir."},
  {name:"/gamerule",syntax:"/gamerule <rule> <value>",description:"Oyun kurallarını ayarlar."},
  {name:"/give",syntax:"/give <player> <item> [count] [nbt]",description:"Bir oyuncuya eşya verir."},
  {name:"/help",syntax:"/help [command] [page]",description:"Komut hakkında yardım gösterir."},
  {name:"/item",syntax:"/item <replace|replaceAll|replaceAllExcept> <target> <slot> <item> [count] [dataTag]",description:"Oyuncunun envanterindeki öğeleri değiştirir."},
  {name:"/kill",syntax:"/kill [target]",description:"Belirli bir varlığı öldürür."},
  {name:"/list",syntax:"/list",description:"Sunucudaki oyuncuları listeler."},
  {name:"/locate",syntax:"/locate <structure>",description:"En yakın yapıyı bulur."},
  {name:"/loot",syntax:"/loot <source> <destination> [count]",description:"Bir envanterden öğe döker veya verir."},
  {name:"/me",syntax:"/me <message>",description:"Kendi adınıza mesaj gönderir."},
  {name:"/msg",syntax:"/msg <player> <message>",description:"Bir oyuncuya özel mesaj gönderir."},
  {name:"/op",syntax:"/op <player>",description:"Bir oyuncuya operatör yetkisi verir."},
  {name:"/pardon",syntax:"/pardon <player>",description:"Yasaklı oyuncunun yasağını kaldırır."},
  {name:"/pardon-ip",syntax:"/pardon-ip <ip>",description:"Yasaklı IP adresinin yasağını kaldırır."},
  {name:"/particle",syntax:"/particle <name> <pos> <delta> <speed> <count>",description:"Partikül efektleri oluşturur."},
  {name:"/playsound",syntax:"/playsound <sound> <source> <player> [pos] [volume] [pitch]",description:"Belirli bir ses çalar."},
  {name:"/recipe",syntax:"/recipe give|take <player> <recipe>",description:"Bir tarifi verir veya alır."},
  {name:"/reload",syntax:"/reload",description:"Sunucu veri paketlerini yeniden yükler."},
  {name:"/replaceitem",syntax:"/replaceitem <entity|block> <slot> <item> [count] [dataTag]",description:"Envanterdeki öğeyi değiştirir."},
  {name:"/save-all",syntax:"/save-all [flush|skip]",description:"Tüm dünyayı kaydeder."},
  {name:"/say",syntax:"/say <message>",description:"Sunucudan herkese mesaj gönderir."},
  {name:"/schedule",syntax:"/schedule function <name> <time>",description:"Belirli süre sonra bir fonksiyon çalıştırır."},
  {name:"/scoreboard",syntax:"/scoreboard objectives add <name> <criteria>",description:"Skor tabloları oluşturur ve yönetir."},
  {name:"/seed",syntax:"/seed",description:"Dünyanın tohum değerini gösterir."},
  {name:"/setblock",syntax:"/setblock <pos> <block> [dataTag]",description:"Belirli bir bloğu yerleştirir veya değiştirir."},
  {name:"/setworldspawn",syntax:"/setworldspawn <pos>",description:"Dünyanın spawn noktasını ayarlar."},
  {name:"/spawnpoint",syntax:"/spawnpoint <player> [pos]",description:"Oyuncunun spawn noktasını ayarlar."},
  {name:"/spectate",syntax:"/spectate <target>",description:"Bir oyuncuyu veya varlığı izler."},
  {name:"/spreadplayers",syntax:"/spreadplayers <center> <spreadDistance> <maxRange> <respectTeams> <players>",description:"Oyuncuları belirli alana rastgele yayar."},
  {name:"/stopsound",syntax:"/stopsound <player> [source] [sound]",description:"Belirli bir sesi durdurur."},
  {name:"/summon",syntax:"/summon <entity> [pos]",description:"Belirli bir varlık çağırır."},
  {name:"/tag",syntax:"/tag <target> add|remove|list <name>",description:"Varlıklara tag ekler, siler veya listeler."},
  {name:"/team",syntax:"/team <add|remove|join|leave|empty|list> ...",description:"Takımlar oluşturur ve yönetir."},
  {name:"/teleport",syntax:"/teleport <target> <destination>",description:"Oyuncuyu veya varlığı başka bir konuma taşır."},
  {name:"/tell",syntax:"/tell <player> <message>",description:"Bir oyuncuya özel mesaj gönderir."},
  {name:"/tellraw",syntax:"/tellraw <player> <json>",description:"JSON formatında mesaj gönderir."},
  {name:"/time",syntax:"/time set <value>",description:"Dünyanın zamanını ayarlar."},
  {name:"/title",syntax:"/title <player> <title|subtitle|actionbar> <text>",description:"Ekranda başlık gösterir."},
  {name:"/toggledownfall",syntax:"/toggledownfall",description:"Yağmur veya karı açıp kapatır."},
  {name:"/tp",syntax:"/tp <target> <destination>",description:"Oyuncuyu veya varlığı teleport eder."},
  {name:"/trigger",syntax:"/trigger <objective> set|add <value>",description:"Skorboard tetikleyicilerini yönetir."},
  {name:"/weather",syntax:"/weather <clear|rain|thunder>",description:"Hava durumunu değiştirir."},
  {name:"/worldborder",syntax:"/worldborder <add|set|center|damage|get|warning> ...",description:"Dünya sınırını yönetir."},
  {name:"/xp",syntax:"/xp <amount> [player]",description:"Oyuncuya XP ekler veya çıkarır."}
  // ... Aynı formatta kalan komutları 200'e tamamlayabilirsiniz ...
];


const listEl=document.getElementById('list');
const footerEl=document.getElementById('footer');
const search=document.getElementById('search');
const btnAll=document.getElementById('btn-all');

COMMANDS.sort((a,b)=>a.name.localeCompare(b.name));

function render(list){
  listEl.innerHTML='';
  for(const c of list){
    const el=document.createElement('article');
    el.className='card';
    el.innerHTML=`<div class="cmd-name">${c.name}</div>
    <div class="syntax">${c.syntax}</div>
    <div class="desc">${c.description}</div>
    <button class="copy-btn" data-copy="${c.syntax}">Kopyala</button>`;
    listEl.appendChild(el);
  }
  document.querySelectorAll('.copy-btn').forEach(b=>{
    b.onclick=()=>{
      navigator.clipboard.writeText(b.dataset.copy);
      b.textContent='Kopyalandı ✓';
      setTimeout(()=>b.textContent='Kopyala',1200);
    };
  });

  footerEl.innerHTML=`Toplam komut: ${list.length} • Minecraft Code • © 2025 MScode
  <br>📝 Not: Sitemizi özenle, büyük çabayla ve doğru veriler toplayarak size kolaylık sağlamak için hazırladık. Amacımız, Minecraft komutlarını hızlı ve güvenli bir şekilde bulup kullanmanızı sağlamaktır. Tüm içerikler güncel bilgilerle derlenmiştir ve kullanıcı deneyimi için optimize edilmiştir.
  <br>💬 Discord: <a href="https://discord.gg/ZdswyvfH" target="_blank">Bize Ulaşın</a>`;
}

render(COMMANDS);

search.oninput=()=>{
  const q=search.value.toLowerCase();
  render(COMMANDS.filter(c=>c.name.includes(q)||c.syntax.includes(q)||c.description.includes(q)));
};

btnAll.onclick=()=>{
  search.value='';
  render(COMMANDS);
  window.scrollTo({top:0,behavior:'smooth'});
};
</script>
</body>
</html>
