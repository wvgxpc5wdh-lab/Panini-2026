<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Panini 2026</title>
    <style>
        *{font-family:system-ui;box-sizing:border-box}
        body{background:#0f172a;padding:15px;margin:0}
        h1{color:#FFD700;text-align:center;font-size:1.6rem}
        .stats{background:#1e293b;padding:12px;border-radius:20px;text-align:center;color:white;margin-bottom:20px}
        .pays{background:#0f172a;border-radius:16px;margin-bottom:20px;padding:12px;border:1px solid #FFD700}
        .pays-nom{color:#FFD700;font-weight:bold;font-size:1.2rem;margin-bottom:10px}
        .stickers{display:grid;grid-template-columns:repeat(5,1fr);gap:8px}
        .sticker{background:#1e293b;padding:8px;text-align:center;border-radius:12px;cursor:pointer}
        .sticker.vert{background:#14532d;border:1px solid #4ade80}
        .code{font-size:0.7rem;color:#94a3b8}
        .vert .code{color:#86efac}
        .num{font-size:1.1rem;font-weight:bold;color:#FFD700}
        .vert .num{color:#4ade80}
        .cb{margin-top:5px;width:16px;height:16px}
    </style>
</head>
<body>
<h1>⚽ PANINI CDM 2026 ⚽</h1>
<div class="stats" id="stats">0 / 0 stickers</div>
<div id="contenu"></div>
<script>
const pays = ["Mexique","France","Brésil","Angleterre","Espagne","Allemagne","Argentine","Portugal","Italie","Belgique","Pays-Bas","Croatie","USA","Maroc","Sénégal","Japon","Australie","Canada","Suisse","Uruguay","Colombie","Corée du Sud","Égypte","Ghana","Cameroun","Tunisie","Algérie","Équateur","Pérou","Chili","Paraguay","Autriche","Turquie","Suède","Danemark","Pologne","Serbie","Ukraine","Écosse","Iran","Arabie Saoudite","Qatar","Nouvelle-Zélande","Côte d'Ivoire","Nigeria","Mali","Grèce","Norvège"];
const codes = {};
pays.forEach(p => { let c = p.slice(0,3).toUpperCase(); if(c==="ÉGY") c="EGY"; if(c==="CÔT") c="CIV"; codes[p]=c; });
codes["Mexique"]="MEX"; codes["France"]="FRA"; codes["Brésil"]="BRA"; codes["Angleterre"]="ENG"; codes["Espagne"]="ESP";
codes["Allemagne"]="GER"; codes["Argentine"]="ARG"; codes["Portugal"]="POR"; codes["Italie"]="ITA"; codes["Belgique"]="BEL";
codes["Pays-Bas"]="NED"; codes["Croatie"]="CRO"; codes["USA"]="USA"; codes["Maroc"]="MAR"; codes["Sénégal"]="SEN";
codes["Japon"]="JPN"; codes["Australie"]="AUS"; codes["Canada"]="CAN"; codes["Suisse"]="SUI"; codes["Uruguay"]="URU";
codes["Colombie"]="COL"; codes["Corée du Sud"]="KOR"; codes["Égypte"]="EGY"; codes["Ghana"]="GHA"; codes["Cameroun"]="CMR";
codes["Tunisie"]="TUN"; codes["Algérie"]="ALG"; codes["Équateur"]="ECU"; codes["Pérou"]="PER"; codes["Chili"]="CHI";
codes["Paraguay"]="PAR"; codes["Autriche"]="AUT"; codes["Turquie"]="TUR"; codes["Suède"]="SWE"; codes["Danemark"]="DEN";
codes["Pologne"]="POL"; codes["Serbie"]="SRB"; codes["Ukraine"]="UKR"; codes["Écosse"]="SCO"; codes["Iran"]="IRN";
codes["Arabie Saoudite"]="KSA"; codes["Qatar"]="QAT"; codes["Nouvelle-Zélande"]="NZL"; codes["Côte d'Ivoire"]="CIV";
codes["Nigeria"]="NGA"; codes["Mali"]="MLI"; codes["Grèce"]="GRE"; codes["Norvège"]="NOR";
let possedes = JSON.parse(localStorage.getItem("panini62") || "{}");
function sauve() { localStorage.setItem("panini62", JSON.stringify(possedes)); affiche(); }
function toggle(p, n) { let id = p+"_"+n; if(possedes[id]) delete possedes[id]; else possedes[id] = true; sauve(); }
function affiche() {
    let total=0, coll=0, html="";
    for(let p of pays) {
        let code = codes[p] || p.slice(0,3);
        html += `<div class="pays"><div class="pays-nom">${p} (${code})</div><div class="stickers">`;
        for(let i=1;i<=20;i++) {
            let id = p+"_"+i;
            let owned = possedes[id];
            total++; if(owned) coll++;
            html += `<div class="sticker ${owned?'vert':''}" onclick="toggle('${p}',${i})">
                        <div class="code">${code}</div>
                        <div class="num">${i}</div>
                        <input class="cb" type="checkbox" ${owned?'checked':''} onclick="event.stopPropagation();toggle('${p}',${i})">
                     </div>`;
        }
        html += `</div></div>`;
    }
    document.getElementById("contenu").innerHTML = html;
    document.getElementById("stats").innerHTML = `📊 ${coll} / ${total} stickers (${Math.round(coll/total*100)}%)`;
}
affiche();
</script>
</body>
</html>
