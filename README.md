# Habla-bebidas
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Habla Bebidas — Hoja de Pedido</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf-autotable/3.8.2/jspdf.plugin.autotable.min.js"></script>
<style>
  :root{--ink:#1a1209;--gold:#b8933a;--gold-light:#e8c97a;--cream:#faf6ee;--paper:#f2ead8;--border:#d4c49a;--muted:#8a7a5a;--accent:#6b2f1a;--green:#2d5a27;--hover:#ede5cc}
  *{box-sizing:border-box;margin:0;padding:0}
  body{background:var(--cream);color:var(--ink);font-family:Arial,sans-serif;min-height:100vh}
  header{background:var(--ink);padding:22px 40px 18px;display:flex;align-items:flex-end;gap:16px;border-bottom:3px solid var(--gold)}
  .logo{font-size:34px;color:var(--gold);font-weight:bold;letter-spacing:-1px}
  .logo-sub{font-size:10px;letter-spacing:4px;color:var(--border);text-transform:uppercase;margin-bottom:5px}
  .container{max-width:1100px;margin:0 auto;padding:28px 20px}
  .client-card{background:var(--paper);border:1.5px solid var(--border);border-radius:4px;padding:20px 24px;margin-bottom:24px;display:grid;grid-template-columns:1fr 1fr 1fr;gap:16px;align-items:end}
  .client-card h2{font-size:11px;letter-spacing:3px;text-transform:uppercase;color:var(--muted);grid-column:1/-1;border-bottom:1px solid var(--border);padding-bottom:8px;margin-bottom:2px}
  .field label{display:block;font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--muted);margin-bottom:5px}
  .field input{width:100%;background:white;border:1.5px solid var(--border);border-radius:3px;padding:8px 10px;font-size:14px;color:var(--ink);transition:border-color .2s}
  .field input:focus{outline:none;border-color:var(--gold)}
  .search-bar{background:var(--ink);border-radius:4px;padding:18px 20px;margin-bottom:24px;display:flex;gap:10px;align-items:center}
  #searchInput{flex:1;background:transparent;border:none;border-bottom:1.5px solid #3a3020;padding:7px 4px;font-size:15px;color:var(--cream)}
  #searchInput::placeholder{color:#5a4f38}
  #searchInput:focus{outline:none;border-color:var(--gold)}
  .sh{font-size:10px;letter-spacing:1.5px;color:#5a4f38;text-transform:uppercase;white-space:nowrap}
  .rl{font-size:10px;letter-spacing:2px;text-transform:uppercase;color:var(--muted);margin-bottom:8px}
  .rl span{color:var(--gold);font-weight:bold}
  table.pt{width:100%;border-collapse:collapse;font-size:13px}
  table.pt thead tr{background:var(--ink);color:var(--gold-light)}
  table.pt thead th{font-size:9px;letter-spacing:2px;text-transform:uppercase;padding:10px 10px;text-align:left;white-space:nowrap}
  table.pt thead th:nth-child(5),table.pt thead th:nth-child(6){text-align:right}
  table.pt thead th:nth-child(7){text-align:center;width:80px}
  table.pt thead th:nth-child(8){text-align:right}
  table.pt tbody tr{border-bottom:1px solid var(--border);transition:background .1s}
  table.pt tbody tr:hover{background:var(--hover)}
  table.pt tbody tr.added{background:#f0f7ee}
  table.pt td{padding:9px 10px;vertical-align:middle}
  .tc{font-size:11px;color:var(--muted)}
  .tn{font-weight:bold;line-height:1.3}
  .tp{color:var(--muted);font-size:12px}
  .tpr{text-align:right;font-size:12px}
  .tpr.iva{color:var(--accent);font-weight:bold}
  .qi{width:58px;text-align:center;border:1.5px solid var(--border);border-radius:3px;padding:4px;font-size:13px;background:white;display:block;margin:0 auto}
  .qi:focus{outline:none;border-color:var(--gold)}
  .ts{text-align:right;font-size:12px;color:var(--green);font-weight:bold}
  .no-r{text-align:center;padding:40px 0;color:var(--muted);font-style:italic;font-size:15px}
  .order-box{background:var(--paper);border:1.5px solid var(--border);border-radius:4px;overflow:hidden}
  .oh{background:var(--ink);color:var(--gold-light);font-size:10px;letter-spacing:3px;text-transform:uppercase;padding:12px 18px;display:flex;justify-content:space-between;align-items:center}
  .oh button{background:none;border:1px solid #3a3020;color:#8a7a5a;font-size:9px;letter-spacing:1px;padding:4px 10px;cursor:pointer;border-radius:2px}
  .oh button:hover{border-color:var(--gold);color:var(--gold-light)}
  .oi{display:grid;grid-template-columns:60px 1fr 70px 110px 110px;gap:10px;padding:9px 18px;border-bottom:1px solid var(--border);font-size:13px;align-items:center}
  .oi:last-child{border-bottom:none}
  .oic{font-size:11px;color:var(--muted)}
  .oiq{text-align:center;color:var(--muted)}
  .ois{text-align:right;font-size:12px}
  .oiv{text-align:right;font-size:12px;color:var(--green);font-weight:bold}
  .oe{padding:18px;text-align:center;color:var(--muted);font-size:13px;font-style:italic}
  .totals-bar{background:var(--ink);padding:14px 18px;display:flex;justify-content:flex-end;gap:36px;align-items:center}
  .tg{text-align:right}
  .tg-l{font-size:9px;letter-spacing:2px;text-transform:uppercase;color:var(--muted);margin-bottom:3px}
  .tg-v{font-size:17px;color:var(--gold-light);font-weight:bold}
  .tg-v.main{font-size:22px;color:var(--gold)}
  .actions{margin-top:18px;display:flex;justify-content:flex-end;gap:10px}
  .btn{font-size:11px;letter-spacing:2px;text-transform:uppercase;padding:11px 22px;border-radius:3px;cursor:pointer;border:none;transition:all .2s}
  .btn-o{background:transparent;border:1.5px solid var(--border);color:var(--muted)}
  .btn-o:hover{border-color:var(--gold);color:var(--ink)}
  .btn-p{background:var(--ink);color:var(--gold-light)}
  .btn-p:hover{background:var(--accent)}
</style>
</head>
<body>
<header>
  <div>
    <div class="logo">Habla</div>
    <div class="logo-sub">Bebidas · Hoja de Pedido</div>
  </div>
</header>
<div class="container">
  <div class="client-card">
    <h2>Datos del Pedido</h2>
    <div class="field"><label>N° de Cliente</label><input type="text" id="clientNum" placeholder="Ej: C-00123"></div>
    <div class="field"><label>Nombre / Negocio</label><input type="text" id="clientName" placeholder="Nombre del cliente"></div>
    <div class="field"><label>Fecha del Pedido</label><input type="date" id="orderDate"></div>
  </div>
  <div class="search-bar">
    <span style="color:var(--gold);font-size:18px">⌕</span>
    <input type="text" id="searchInput" placeholder="Buscar por código o nombre del producto…" autocomplete="off">
    <div class="sh">Código · Nombre</div>
  </div>
  <div style="margin-bottom:28px">
    <div class="rl" id="rl">Ingrese un término para buscar productos</div>
    <div id="rt"></div>
  </div>
  <div class="order-box">
    <div class="oh"><span>Resumen del Pedido</span><button onclick="clearOrder()">Limpiar pedido</button></div>
    <div id="oi"><div class="oe">Aún no ha agregado productos.</div></div>
    <div class="totals-bar">
      <div class="tg"><div class="tg-l">Total sin IVA</div><div class="tg-v" id="tSin">CRC 0.00</div></div>
      <div class="tg"><div class="tg-l">Total con IVA</div><div class="tg-v main" id="tCon">CRC 0.00</div></div>
    </div>
  </div>
  <div class="actions">
    <button class="btn btn-o" onclick="clearOrder()">Limpiar</button>
    <button class="btn btn-p" onclick="generarPDF()">⬇ Descargar PDF</button>
  </div>
</div>
<script>
const P=[
  [264,"Cutty Sark 18 Anos","Escocia","750 ml.","43.0%",56025,63308.25],
  [340,"Ardbeg 10 Anos","Escocia","700 ml.","46.0%",57520,64997.60],
  [339,"Glenmorangie Tale of Ice Cream","Escocia","700 ml.","43.0%",80250,90682.50],
  [343,"Glenmorangie The Tribute","Escocia","1000 ml.","43.0%",87790,99202.70],
  [344,"Glenmorangie The Elementa","Escocia","1000 ml.","43.0%",62755,70913.15],
  [345,"Glenmorangie The Accord","Escocia","1000 ml.","43.0%",57520,64997.60],
  [346,"Glenmorangie 18 Anos","Escocia","700 ml.","43.0%",116205,131311.65],
  [347,"Glenmorangie Nectar D Or","Escocia","700 ml.","46.0%",71105,80348.65],
  [349,"Glenmorangie La Santa","Escocia","700 ml.","46.0%",57520,64997.60],
  [350,"Glenmorangie Quinta Ruban 14 Anos","Escocia","700 ml.","46.0%",61665,69681.45],
  [352,"Glenmorangie Original 10 Anos","Escocia","50 ml.","40.0%",5795,6548.35],
  [353,"Glenmorangie Original 10 Anos","Escocia","1000 ml.","40.0%",44810,50635.30],
  [372,"Tomatin 18 anos","Escocia","700 ml.","43.0%",139500,157635.00],
  [373,"Tomatin 12 anos","Escocia","700 ml.","46.0%",41230,46589.90],
  [374,"Tomatin Legacy","Escocia","700 ml.","43.0%",28450,32148.50],
  [389,"Busker Irish Whisky Triple Cask","Irlanda","750 ml.","40.0%",15890,17955.70],
  [391,"Busker Irish Whisky Single Malt","Irlanda","700 ml.","44.3%",19760,22328.80],
  [392,"Busker Irish Whisky Single Grain","Irlanda","700 ml.","44.3%",19760,22328.80],
  [393,"Busker Irish Whisky Single Pot Still","Irlanda","700 ml.","44.3%",19760,22328.80],
  [394,"Busker Irish Whisky Triple Cask","Irlanda","50 ml.","40.0%",1910,2158.30],
  [445,"Jim Beam White","EE.UU.","50 ml.","40.0%",1530,1728.90],
  [447,"Jim Beam White","EE.UU.","1000 ml.","40.0%",18970,21436.10],
  [448,"Jim Beam White","EE.UU.","750 ml.","40.0%",14940,16882.20],
  [450,"Jim Beam Black","EE.UU.","750 ml.","43.0%",20445,23102.85],
  [451,"Jim Beam Black","EE.UU.","1000 ml.","43.0%",25650,28984.50],
  [452,"Jim Beam Black","EE.UU.","50 ml.","43.0%",1910,2158.30],
  [471,"Jim Beam Honey","EE.UU.","1000 ml.","32.5%",18250,20622.50],
  [472,"Jim Beam Honey","EE.UU.","700 ml.","32.5%",13415,15158.95],
  [477,"1792 Small Bourbon","EE.UU.","750 ml.","46.9%",23600,26668.00],
  [478,"Buffalo Trace","EE.UU.","750 ml.","45.0%",25745,29091.85],
  [480,"Fireball Cinammon Whisky","Canada","1000 ml.","33.0%",16380,18509.40],
  [481,"Fireball Cinammon Whisky","Canada","750 ml.","33.0%",13635,15407.55],
  [482,"Fireball Cinammon Whisky","Canada","200 ml.","33.0%",4587.59,5183.98],
  [483,"Fireball Cinammon Whisky","Canada","50 ml.","33.0%",1315,1485.95],
  [380,"IWAI","Japon","750 ml.","40.0%",46300,52319.00],
  [381,"IWAI Tradition","Japon","750 ml.","40.0%",62275,70370.75],
  [494,"Firefly Peach Moonshine","EE.UU.","750 ml.","20.56%",13720,15503.60],
  [500,"Southern Comfort","EE.UU.","750 ml.","35.0%",13950,15763.50],
  [503,"Templeton 4 Year","EE.UU.","750 ml.","40.0%",29645,33498.85],
  [504,"Templeton 6 Year","EE.UU.","750 ml.","45.8%",32300,36499.00],
  [505,"Sazerac Rye 6 Year","EE.UU.","750 ml.","45.0%",25700,29041.00],
  [506,"Sheep Dog Peanut Butter Whiskey","EE.UU.","750 ml.","35.0%",12000,13560.00],
  [885,"Don Q Gran Reserva XO","Puerto Rico","750 ml.","40.0%",21460,24249.80],
  [886,"Don Q 7 Anos","Puerto Rico","750 ml.","40.0%",17300,19549.00],
  [887,"Don Q Gold","Puerto Rico","1000 ml.","40.0%",10045,11350.85],
  [888,"Don Q Gold","Puerto Rico","750 ml.","40.0%",8450,9548.50],
  [889,"Don Q Cristal","Puerto Rico","1000 ml.","40.0%",10045,11350.85],
  [890,"Don Q Cristal","Puerto Rico","750 ml.","40.0%",8450,9548.50],
  [892,"Don Q Coco","Puerto Rico","750 ml.","21.0%",9650,10904.50],
  [893,"Don Q Limon","Puerto Rico","750 ml.","30.0%",9650,10904.50],
  [918,"Dos Maderas PX 5+5","Espana","750 ml.","40.0%",26275,29690.75],
  [920,"Ron Diplomatico Reserva Exclusiva","Venezuela","700 ml.","40.0%",24520,27707.60],
  [952,"Ron Diplomatico Reserva Exclusiva","Venezuela","50 ml.","40.0%",3572,4036.36],
  [953,"Ron Diplomatico Ambassador","Venezuela","700 ml.","47.0%",159090,179771.70],
  [954,"Ron Diplomatico Mantuano","Venezuela","700 ml.","40.0%",17660,19955.80],
  [955,"Ron Diplomatico Planas","Venezuela","700 ml.","47.0%",17660,19955.80],
  [956,"Barbancourt Blanco Haitian Proof","Haiti","700 ml.","55.0%",11685,13204.05],
  [957,"Barbancourt 3 Stars 4 Years","Haiti","700 ml.","40.0%",10885,12300.05],
  [958,"Barbancourt 5 Stars 8 Years","Haiti","700 ml.","43.0%",17325,19577.25],
  [959,"Barbancourt Estate Reserve 15 Years","Haiti","700 ml.","43.0%",29660,33515.80],
  [967,"Belvedere Night Sabre","Polonia","1750 ml.","40.0%",81340,91914.20],
  [971,"Belvedere","Polonia","1000 ml.","40.0%",32040,36205.20],
  [973,"Belvedere","Polonia","50 ml.","40.0%",4640,5243.20],
  [974,"Belvedere Bartezek","Polonia","1000 ml.","40.0%",42610,48149.30],
  [975,"Belvedere Smogory","Polonia","1000 ml.","40.0%",42610,48149.30],
  [976,"Belvedere Chrome","Polonia","700 ml.","40.0%",33580,37945.40],
  [977,"Belvedere Summer","Polonia","700 ml.","40.0%",24670,27877.10],
  [978,"Belvedere 10","Polonia","700 ml.","40.0%",105430,119135.90],
  [979,"Tito's Vodka","EE.UU.","1750 ml.","40.0%",29685,33544.05],
  [980,"Tito's Vodka","EE.UU.","1000 ml.","40.0%",20285,22922.05],
  [981,"Tito's Vodka","EE.UU.","750 ml.","40.0%",16935,19136.55],
  [982,"Tito's Vodka","EE.UU.","50 ml.","40.0%",1965,2220.45],
  [983,"Tito's Vodka","EE.UU.","200 ml.","40.0%",6430,7265.90],
  [995,"Crown Russe Vodka","EE.UU.","1000 ml.","40.0%",5125,5791.25],
  [1008,"Fair Quinoa Vodka","Francia","750 ml.","40.0%",22545,25475.85],
  [1009,"Svedka Vodka","Suecia","1000 ml.","40.0%",12030,13593.90],
  [1010,"Svedka Vodka","Suecia","750 ml.","40.0%",9930,11220.90],
  [1011,"Svedka Vodka Blue Raspberry","Suecia","750 ml.","35.0%",11055,12492.15],
  [1012,"Svedka Vodka Mango Pineapple","Suecia","750 ml.","35.0%",11055,12492.15],
  [1050,"Larios","Espana","700 ml.","37.5%",8585,9701.05],
  [1051,"Larios Rose","Espana","700 ml.","37.5%",10940,12362.20],
  [1052,"Larios 12","Espana","700 ml.","40.0%",11090,12531.70],
  [1062,"Gvine June Watermelon","Francia","700 ml.","37.5%",21650,24464.50],
  [1063,"Gvine June Mango Passion","Francia","700 ml.","37.5%",21650,24464.50],
  [1067,"Fifty Pounds","Inglaterra","700 ml.","43.5%",31710,35832.30],
  [1068,"Puerto de Indias Strawberry","Espana","750 ml.","37.5%",19100,21583.00],
  [1069,"Puerto de Indias Strawberry","Espana","50 ml.","37.5%",1890,2135.70],
  [1070,"Puerto de Indias Strawberry","Espana","1000 ml.","37.5%",22800,25764.00],
  [1073,"Puerto de Indias Classic","Espana","750 ml.","40.0%",16115,18209.95],
  [1074,"Gvine Floraison","Francia","700 ml.","45.0%",25200,28476.00],
  [1075,"Gvine Nouaison","Francia","700 ml.","40.0%",27000,30510.00],
  [1076,"Puerto de Indias Guadalquivir","Espana","700 ml.","37.5%",19100,21583.00],
  [1078,"Gvine June Peche","Francia","700 ml.","37.5%",21650,24464.50],
  [1079,"Gvine June Poire","Francia","700 ml.","37.5%",21650,24464.50],
  [1080,"Langley's London Dry Gin","Inglaterra","700 ml.","41.7%",11940,13492.20],
  [1081,"Langley's London Old Tom","Inglaterra","700 ml.","47.0%",14270,16125.10],
  [1084,"Crown Russe Gin","EE.UU.","1000 ml.","40.0%",5525,6243.25],
  [1086,"Puerto de Indias Classic","Espana","50 ml.","40.0%",1890,2135.70],
  [1089,"Puerto de Indias Blackberry","Espana","1000 ml.","37.5%",22800,25764.00],
  [1090,"Puerto de Indias Blackberry","Espana","750 ml.","37.5%",19100,21583.00],
  [1091,"Puerto de Indias Blackberry","Espana","50 ml.","37.5%",1890,2135.70],
  [1093,"Condesa Gin Clasica","Mexico","750 ml.","43.0%",21200,23956.00],
  [1094,"Condesa Gin Xoconostle y Azahar","Mexico","750 ml.","43.0%",21200,23956.00],
  [1095,"Gin Mare","Espana","1000 ml.","42.7%",32375,36583.75],
  [1096,"Gin Mare","Espana","700 ml.","42.7%",24480,27662.40],
  [1099,"Gin Mare","Espana","50 ml.","42.7%",2870,3243.10],
  [1127,"Recuerdo de Oaxaca Abocado","Mexico","750 ml.","40.0%",16610,18769.30],
  [1128,"Recuerdo de Oaxaca Joven","Mexico","750 ml.","40.0%",15610,17639.30],
  [1129,"Senorio Abocado con Gusano","Mexico","750 ml.","40.0%",28910,32668.30],
  [1130,"Zignum Anejo","Mexico","700 ml.","40.0%",38110,43064.30],
  [1131,"Zignum Reposado","Mexico","700 ml.","40.0%",27600,31188.00],
  [1132,"Zignum Silver","Mexico","700 ml.","40.0%",24850,28080.50],
  [1133,"Senorio Anejo","Mexico","750 ml.","40.0%",41680,47098.40],
  [1134,"Senorio Reposado","Mexico","750 ml.","40.0%",31585,35691.05],
  [1135,"Senorio Joven","Mexico","750 ml.","40.0%",27600,31188.00],
  [1136,"Nosotros Chespirito","Mexico","700 ml.","-",35920,40589.60],
  [1137,"Nosotros Reposado","Mexico","750 ml.","40.0%",31690,35809.70],
  [1138,"Nosotros Blanco","Mexico","750 ml.","40.0%",27490,31063.70],
  [1139,"Nosotros Reposado","Mexico","50 ml.","40.0%",4315,4875.95],
  [1140,"Nosotros Blanco","Mexico","50 ml.","40.0%",3990,4508.70],
  [1141,"Nosotros Mezcal","Mexico","750 ml.","42.0%",43930,49640.90],
  [1142,"Nosotros Madera Anejo","Mexico","750 ml.","40.0%",91000,102830.00],
  [1145,"Volcan de mi Tierra Cristalino","Mexico","750 ml.","40.0%",55175,62347.75],
  [1146,"Volcan de mi Tierra Reposado","Mexico","750 ml.","40.0%",45285,51172.05],
  [1147,"Volcan de mi Tierra Blanco","Mexico","750 ml.","40.0%",38625,43646.25],
  [1148,"Volcan de mi Tierra XA","Mexico","750 ml.","40.0%",235000,265550.00],
  [1149,"Volcan de mi Tierra Tahona","Mexico","750 ml.","40.0%",235000,265550.00],
  [1150,"Mi Campo Blanco","Mexico","750 ml.","40.0%",21480,24272.40],
  [1151,"Mi Campo Reposado","Mexico","750 ml.","40.0%",21880,24724.40],
  [1152,"Herradura Seleccion Suprema","Mexico","750 ml.","40.0%",254935,288076.55],
  [1155,"Herradura Blanco","Mexico","750 ml.","40.0%",30755,34753.15],
  [1156,"Herradura Reposado","Mexico","750 ml.","40.0%",33545,37905.85],
  [1157,"Herradura Anejo","Mexico","750 ml.","40.0%",45675,51612.75],
  [1159,"Herradura Blanco","Mexico","50 ml.","40.0%",3740,4226.20],
  [1160,"Herradura Reposado","Mexico","50 ml.","40.0%",3740,4226.20],
  [1161,"Herradura Ultra","Mexico","750 ml.","40.0%",45675,51612.75],
  [1163,"El Jimador Blanco","Mexico","50 ml.","35.0%",1370,1548.10],
  [1165,"El Jimador Blanco","Mexico","750 ml.","35.0%",14575,16469.75],
  [1167,"El Jimador Reposado","Mexico","750 ml.","35.0%",15145,17113.85],
  [1168,"El Jimador Reposado","Mexico","200 ml.","35.0%",5175,5847.75],
  [1169,"El Jimador Reposado","Mexico","50 ml.","35.0%",1445,1632.85],
  [1170,"El Jimador Cristalino","Mexico","700 ml.","35.0%",19670,22227.10],
  [1276,"Peychauds Bitters","EE.UU.","148 ml.","35.0%",6100,6893.00],
  [1293,"Cardenal Mendoza Angelus","Espana","750 ml.","40.0%",31070,35109.10],
  [1296,"El Bandarra al Fresco","Espana","1000 ml.","14.0%",13935,15746.55],
  [1297,"Isolabella Sambuca","Italia","700 ml.","40.0%",13936,15747.68],
  [1298,"Isolabella Limoncello","Italia","700 ml.","30.0%",12430,14045.90],
  [1302,"Fire Monkey","Costa Rica","750 ml.","30.0%",16060,18147.80],
  [1305,"Luxumus","Espana","700 ml.","31.0%",14270,16125.10],
  [1310,"Tia Maria Coffee Liqueur","Italia","700 ml.","20.0%",17895,20221.35],
  [1314,"Disaronno Amaretto","Italia","1000 ml.","28.0%",19100,21583.00],
  [1315,"Disaronno Amaretto","Italia","700 ml.","28.0%",14575,16469.75],
  [1316,"Disaronno Amaretto","Italia","375 ml.","28.0%",8965,10130.45],
  [1317,"Disaronno Amaretto","Italia","50 ml.","28.0%",1260,1423.80],
  [1320,"Disaronno Velvet","Italia","700 ml.","17.0%",14575,16469.75],
  [1378,"Airisbei Crema","Espana","750 ml.","17.0%",6160,6960.80],
  [1389,"Molly's Irish Cream Coconut","Irlanda","750 ml.","17.0%",10980,12407.40],
  [1390,"Molly's Irish Cream","Irlanda","1000 ml.","17.0%",13650,15424.50],
  [1391,"Molly's Irish Cream","Irlanda","750 ml.","17.0%",10980,12407.40],
  [1392,"Molly's Irish Cream","Irlanda","50 ml.","17.0%",1790,2022.70],
  [1393,"Cream Heroes Fresa","Espana","700 ml.","17.0%",10445,11802.85],
  [1394,"Cream Heroes Mango","Espana","700 ml.","17.0%",10445,11802.85],
  [1397,"Cream Heroes Cafe","Espana","700 ml.","17.0%",10445,11802.85],
  [1398,"Cream Heroes Coco","Espana","700 ml.","17.0%",10445,11802.85],
  [1400,"Mandarine Napoleon","Belgica","700 ml.","38.0%",23125,26131.25],
  [1402,"Mandarine Napoleon","Belgica","375 ml.","38.0%",12390,14000.70],
  [1490,"Bols Menta Verde","EE.UU.","1000 ml.","30.0%",10805,12209.65],
  [1491,"Bols Menta Blanca","EE.UU.","1000 ml.","30.0%",10805,12209.65],
  [1492,"Bols Orange Curacao","EE.UU.","1000 ml.","30.0%",10805,12209.65],
  [1500,"Mr. Boston Amaretto","EE.UU.","1000 ml.","21.0%",5355,6051.15],
  [1501,"Mr. Boston Anisette","EE.UU.","1000 ml.","21.0%",5690,6429.70],
  [1502,"Mr. Boston Apricot Brandy","EE.UU.","1000 ml.","21.0%",8260,9333.80],
  [1503,"Mr. Boston Banana","EE.UU.","1000 ml.","21.0%",5355,6051.15],
  [1504,"Mr. Boston Blue Curacao","EE.UU.","1000 ml.","21.0%",5355,6051.15],
  [1505,"Mr. Boston Cacao Dark","EE.UU.","1000 ml.","21.0%",5355,6051.15],
  [1506,"Mr. Boston Cafe","EE.UU.","1000 ml.","21.0%",5690,6429.70],
  [1507,"Mr. Boston Melon","EE.UU.","1000 ml.","21.0%",5355,6051.15],
  [1508,"Mr. Boston Menta Verde","EE.UU.","1000 ml.","21.0%",5690,6429.70],
  [1509,"Mr. Boston Peach","EE.UU.","1000 ml.","21.0%",5355,6051.15],
  [1510,"Mr. Boston Sour Apple","EE.UU.","1000 ml.","21.0%",5355,6051.15],
  [1511,"Mr. Boston Sour Cherry","EE.UU.","1000 ml.","21.0%",5355,6051.15],
  [1512,"Mr. Boston Sour Strawberry","EE.UU.","1000 ml.","21.0%",5355,6051.15],
  [1513,"Mr. Boston Triple Sec","EE.UU.","1000 ml.","21.0%",5355,6051.15],
  [1514,"Mr. Boston Watermelon","EE.UU.","1000 ml.","21.0%",5355,6051.15],
  [1563,"DeKuyper Blackberry","Holanda","700 ml.","20.0%",10320,11661.60],
  [1565,"DeKuyper Cranberry","Holanda","700 ml.","15.0%",10320,11661.60],
  [1566,"DeKuyper Menta Verde","Holanda","700 ml.","24.0%",10320,11661.60],
  [1567,"DeKuyper Menta Blanca","Holanda","700 ml.","24.0%",10320,11661.60],
  [1571,"DeKuyper Spicy Chilli","Holanda","700 ml.","35.0%",10320,11661.60],
  [1574,"DeKuyper Grapefruit","Holanda","700 ml.","15.0%",10320,11661.60],
  [1575,"DeKuyper Mango","Holanda","700 ml.","15.0%",10320,11661.60],
  [1578,"Peachtree","Holanda","700 ml.","20.0%",10320,11661.60],
  [1580,"DeKuyper Triple Sec","Holanda","700 ml.","40.0%",10320,11661.60],
  [1583,"DeKuyper Creme Cacao Brown","Holanda","700 ml.","24.0%",10320,11661.60],
  [1586,"DeKuyper Coconut","Holanda","700 ml.","20.0%",10320,11661.60],
  [1587,"Caleno Ligth Zesty","Colombia","500 ml.","0.0%",16300,18419.00],
  [1588,"Caleno Dark Spicy","Colombia","500 ml.","0.0%",16300,18419.00],
  [1692,"Fauconnier Triple Sec","Francia","700 ml.","20.0%",5440,6147.20],
  [1731,"La Quintinye Vermouth Rouge","Francia","750 ml.","16.5%",14215,16062.95],
  [1732,"La Quintinye Vermouth Blanc","Francia","750 ml.","16.0%",14215,16062.95],
  [1733,"La Quintinye Vermouth Extra Dry","Francia","750 ml.","17.0%",14215,16062.95],
  [1734,"El Bandarra Vermouth Rojo","Espana","500 ml.","15.0%",9705,10966.65],
  [1772,"Camus XO","Francia","375 ml.","40.0%",74175,83817.75],
  [1775,"Gran Duque Del Alba","Espana","750 ml.","40.0%",34950,39493.50],
  [1777,"Camus XO Luxury Pack","Francia","700 ml.","40.0%",154650,174754.50],
  [1778,"Cardenal Mendoza","Espana","750 ml.","40.0%",48015,54256.95],
  [1781,"Camus VS","Francia","700 ml.","40.0%",32985,37273.05],
  [1782,"Camus VSOP","Francia","700 ml.","40.0%",46265,52279.45],
  [1788,"Cardenal Mendoza Carta Real","Espana","750 ml.","40.0%",99650,112604.50],
  [1790,"Brandy Romate","Espana","750 ml.","36.0%",9855,11136.15],
  [1791,"Brandy Romate","Espana","200 ml.","36.0%",2370,2678.10],
  [1795,"Avallen Calvados","Francia","700 ml.","40.0%",27255,30798.15],
  [1900,"Dom Perignon Blanc","Francia","750 ml.","12.5%",154600,174698.00],
  [1901,"Dom Perignon Rose","Francia","750 ml.","12.5%",255040,288195.20],
  [1903,"Dom Perignon Blanc Plenitude 2","Francia","750 ml.","12.5%",350000,395500.00],
  [1905,"Moet Chandon Rose Imperial","Francia","750 ml.","12.0%",50590,57166.70],
  [1906,"Moet Chandon Rose Imperial","Francia","200 ml.","12.0%",16450,18588.50],
  [1915,"Moet Chandon Grand Vintage Blanc","Francia","750 ml.","12.0%",61590,69596.70],
  [1916,"Moet Chandon Grand Vintage Rose","Francia","750 ml.","12.0%",70045,79150.85],
  [1917,"Moet Chandon Ice Imperial","Francia","750 ml.","12.0%",47860,54081.80],
  [1918,"Moet Chandon Ice Imperial Rose","Francia","750 ml.","12.0%",55765,63014.45],
  [1920,"Moet Chandon Brut Imperial","Francia","750 ml.","12.0%",37595,42482.35],
  [1921,"Moet Chandon Brut Imperial","Francia","200 ml.","12.0%",12115,13689.95],
  [1924,"Moet Chandon Brut Imperial","Francia","375 ml.","12.0%",22530,25458.90],
  [1925,"Moet Chandon Brut Imperial","Francia","1500 ml.","12.0%",74715,84427.95],
  [1928,"Moet Chandon Nectar Imperial Rose","Francia","750 ml.","12.0%",52715,59567.95],
  [1930,"Moet Chandon Nectar Imperial","Francia","750 ml.","12.0%",44420,50194.60],
  [2022,"Golden Love Chardonnay Brut","Chile","750 ml.","12.5%",4000,4520.00],
  [2046,"Chandon Extra Brut","Argentina","750 ml.","12.5%",14270,16125.10],
  [2047,"Chandon Demi Sec","Argentina","750 ml.","12.5%",14270,16125.10],
  [2049,"Chandon Extra Brut","Argentina","187 ml.","12.5%",4165,4706.45],
  [2053,"Chandon Rose","Argentina","750 ml.","13.0%",16430,18565.90],
  [2057,"Chandon Delice","Argentina","750 ml.","11.5%",16430,18565.90],
  [2059,"Chandon Garden Spritz","Argentina","750 ml.","11.5%",15560,17582.80],
  [2060,"Mateus Sparkling Rose","Portugal","750 ml.","11.5%",8315,9395.95],
  [2080,"La Madrilena","Guatemala","710 ml.","4.0%",3260,3683.80],
  [2338,"Chateau Loudenne Blanc","Francia","750 ml.","13.5%",17900,20227.00],
  [3073,"Balduzzi Classic Cabernet Sauvignon","Chile","750 ml.","13.0%",4425,5000.25],
  [3074,"Balduzzi Classic Merlot","Chile","750 ml.","13.0%",4425,5000.25],
  [3075,"Balduzzi Classic Carmenere","Chile","750 ml.","13.0%",4425,5000.25],
  [3076,"Balduzzi Reserva Cabernet Sauvignon","Chile","750 ml.","13.5%",5230,5909.90],
  [3077,"Balduzzi Reserva Merlot","Chile","750 ml.","13.5%",5230,5909.90],
  [3091,"Twin View Estates Cabernet Sauvignon","Chile","750 ml.","13.0%",3100,3503.00],
  [3092,"Twin View Estates Merlot","Chile","750 ml.","13.0%",3100,3503.00],
  [3093,"Twin View Estates Carmenere","Chile","750 ml.","13.0%",3100,3503.00],
  [3143,"Adobe Cabernet Sauvignon","Chile","750 ml.","13.5%",7550,8531.50],
  [3144,"Adobe Cabernet Sauvignon","Chile","375 ml.","13.5%",3900,4407.00],
  [3145,"Adobe Merlot","Chile","750 ml.","13.5%",7550,8531.50],
  [3146,"Adobe Carmenere","Chile","750 ml.","13.5%",7550,8531.50],
  [3148,"Adobe Syrah","Chile","750 ml.","14.0%",7550,8531.50],
  [3149,"Adobe Pinot Noir","Chile","750 ml.","14.0%",7550,8531.50],
  [3150,"Adobe Malbec","Chile","750 ml.","13.5%",7550,8531.50],
  [3151,"Novas Cabernet Sauvignon","Chile","750 ml.","14.5%",9750,11017.50],
  [3152,"Novas Carmenere","Chile","750 ml.","14.5%",9750,11017.50],
  [3153,"Novas Pinot Noir","Chile","750 ml.","13.5%",9750,11017.50],
  [3156,"Salvaje","Chile","750 ml.","13.0%",14420,16294.60],
  [3157,"Coyam","Chile","750 ml.","14.5%",20180,22803.40],
  [3158,"Ge","Chile","750 ml.","14.5%",51475,58166.75],
  [3159,"Maycas de Limari Pinot Noir","Chile","750 ml.","13.0%",17045,19260.85],
  [3163,"Signos de Origen Syrah","Chile","750 ml.","14.0%",21805,24639.65],
  [3164,"Signos de Origen Pinot Noir","Chile","750 ml.","13.5%",15490,17503.70],
  [3167,"Los Riscos Cabernet Sauvignon","Chile","750 ml.","13.0%",3100,3503.00],
  [3168,"Los Riscos Merlot","Chile","750 ml.","13.0%",3100,3503.00],
  [3169,"Los Riscos Carmenere","Chile","750 ml.","13.0%",3100,3503.00],
  [3170,"Toro de Piedra Cabernet Sauvignon","Chile","750 ml.","14.0%",11415,12898.95],
  [3171,"Toro de Piedra Carmenere","Chile","750 ml.","14.0%",11415,12898.95],
  [3172,"Toro de Piedra Syrah Cabernet Sauvignon","Chile","750 ml.","14.0%",11415,12898.95],
  [3200,"Twin View Estates Sauvignon Blanc","Chile","750 ml.","12.5%",3100,3503.00],
  [3201,"Twin View Estates Chardonnay","Chile","750 ml.","12.5%",3100,3503.00],
  [3206,"Adobe Sauvignon Blanc","Chile","750 ml.","12.0%",7550,8531.50],
  [3207,"Adobe Chardonnay","Chile","750 ml.","13.5%",7550,8531.50],
  [3213,"Maycas de Limari Chardonnay","Chile","750 ml.","13.0%",14295,16153.35],
  [3215,"Los Riscos Sauvignon Blanc","Chile","750 ml.","13.0%",3100,3503.00],
  [3216,"Los Riscos Chardonnay","Chile","750 ml.","13.5%",3100,3503.00],
  [3221,"Novas Sauvignon Blanc","Chile","750 ml.","13.5%",9750,11017.50],
  [3222,"Novas Chardonnay","Chile","750 ml.","13.5%",9750,11017.50],
  [3223,"Balduzzi Classic Sauvignon Blanc","Chile","750 ml.","13.0%",4425,5000.25],
  [3224,"Balduzzi Reserva Sauvignon Blanc","Chile","750 ml.","13.5%",5230,5909.90],
  [3262,"Los Riscos Rose","Chile","750 ml.","13.5%",3100,3503.00],
  [3263,"Adobe Rose","Chile","750 ml.","12.0%",7550,8531.50],
  [3264,"Tais Rose","Chile","750 ml.","12.5%",9750,11017.50],
  [3325,"Rioja Bordon Crianza","Espana","750 ml.","13.5%",10645,12028.85],
  [3327,"Rioja Bordon Reserva","Espana","750 ml.","14.0%",18135,20492.55],
  [3328,"Rioja Bordon Gran Reserva","Espana","750 ml.","14.0%",23680,26758.40],
  [3331,"Rioja Bordon De Anglade Crianza","Espana","750 ml.","13.5%",13795,15588.35],
  [3348,"Habla N16","Espana","750 ml.","14.5%",26570,30024.10],
  [3349,"Habla N17","Espana","750 ml.","14.5%",26570,30024.10],
  [3350,"Habla N18","Espana","750 ml.","14.0%",26570,30024.10],
  [3352,"Habla del Silencio","Espana","750 ml.","14.5%",12140,13718.20],
  [3353,"Habla de la Tierra","Espana","750 ml.","13.0%",9180,10373.40],
  [3354,"Habla N24","Espana","750 ml.","14.0%",26570,30024.10],
  [3355,"Habla N28","Espana","750 ml.","14.0%",26570,30024.10],
  [3361,"Emina Crianza Ribera del Duero","Espana","750 ml.","14.0%",18640,21063.20],
  [3362,"Emina Pasion Ribera del Duero","Espana","750 ml.","14.5%",11580,13085.40],
  [3370,"Emina Rueda","Espana","750 ml.","13.0%",7350,8305.50],
  [3377,"Espeto Blanco","Espana","750 ml.","12.5%",5935,6706.55],
  [3378,"Paso a Paso Tinto","Espana","750 ml.","14.0%",8905,10062.65],
  [3379,"Paso a Paso Blanco","Espana","750 ml.","12.0%",8905,10062.65],
  [3380,"Volver","Espana","750 ml.","15.0%",16620,18780.60],
  [3383,"Tarima Hill","Espana","750 ml.","15.0%",16620,18780.60],
  [3385,"Tarima Seleccion Monastrell","Espana","750 ml.","14.5%",8905,10062.65],
  [3386,"Triga","Espana","750 ml.","16.0%",46275,52290.75],
  [3387,"Quinta 67","Espana","750 ml.","15.0%",18110,20464.30],
  [3388,"Quinta de Rafa","Espana","750 ml.","14.5%",9990,11288.70],
  [3389,"Volver Cuvee","Espana","750 ml.","15.5%",25410,28713.30],
  [3391,"Manzanos Crianza","Espana","750 ml.","13.5%",16885,19080.05],
  [3403,"Habla Duende","Espana","750 ml.","12.5%",21650,24464.50],
  [3404,"Habla de Ti","Espana","750 ml.","12.5%",9535,10774.55],
  [3405,"Habla del Mar","Espana","750 ml.","12.0%",13225,14944.25],
  [3406,"Habla Rita","Espana","750 ml.","12.5%",18065,20413.45],
  [3410,"Habla de Ti Rose","Espana","750 ml.","12.5%",9535,10774.55],
  [3415,"Matsu El Viejo","Espana","750 ml.","15.0%",34070,38499.10],
  [3416,"Matsu El Recio","Espana","750 ml.","14.5%",14560,16452.80],
  [3417,"Matsu El Picaro","Espana","750 ml.","14.5%",9185,10379.05],
  [3418,"Lopez De Haro Gran Reserva","Espana","750 ml.","14.0%",17610,19899.30],
  [3419,"Lopez De Haro Reserva","Espana","750 ml.","14.0%",10980,12407.40],
  [3420,"Lopez De Haro Crianza","Espana","750 ml.","13.5%",7940,8972.20],
  [3421,"Lopez De Haro Tempranillo","Espana","750 ml.","13.5%",7045,7960.85],
  [3422,"Lopez De Haro Blanco","Espana","750 ml.","12.5%",7045,7960.85],
  [3460,"Comuna Malbec","Argentina","750 ml.","13.0%",5565,6288.45],
  [3461,"Comuna Cabernet Sauvignon","Argentina","750 ml.","13.5%",5565,6288.45],
  [3463,"Comuna Chardonnay","Argentina","750 ml.","13.5%",5565,6288.45],
  [3464,"Enzo Bianchi Corte","Argentina","750 ml.","14.7%",49000,55370.00],
  [3465,"Enzo Bianchi Malbec","Argentina","750 ml.","15.0%",49000,55370.00],
  [3466,"Bianchi IV Generacion Gran Corte","Argentina","750 ml.","14.7%",30435,34391.55],
  [3467,"Bianchi Particular Malbec","Argentina","750 ml.","15.0%",21145,23893.85],
  [3468,"Bianchi Particular Cabernet Sauvignon","Argentina","750 ml.","14.8%",21145,23893.85],
  [3469,"Familia Bianchi Malbec","Argentina","750 ml.","14.5%",11565,13068.45],
  [3470,"Familia Bianchi Cabernet Sauvignon","Argentina","750 ml.","14.0%",11565,13068.45],
  [3471,"Bianchi Varietal Malbec","Argentina","750 ml.","14.5%",7040,7955.20],
  [3472,"Bianchi Varietal Cabernet Sauvignon","Argentina","750 ml.","14.2%",7040,7955.20],
  [3474,"Don Valentin Red Blend","Argentina","750 ml.","12.8%",6360,7186.80],
  [3475,"Don Valentin White Blend","Argentina","750 ml.","12.8%",6360,7186.80],
  [3476,"New Age White","Argentina","750 ml.","9.9%",6310,7130.30],
  [3477,"New Age Rose","Argentina","750 ml.","9.9%",6310,7130.30],
  [3480,"Alidis VS","Espana","750 ml.","15.0%",55184,62357.92],
  [3481,"Alidis Expresion","Espana","750 ml.","14.0%",37773,42683.49],
  [3482,"Alidis Gran Reserva","Espana","750 ml.","14.5%",43200,48816.00],
  [3483,"Alidis Reserva","Espana","750 ml.","14.0%",19916,22505.08],
  [3484,"Alidis 6 Meses","Espana","750 ml.","14.0%",8524,9632.12],
  [3485,"Alidis Crianza","Espana","750 ml.","14.0%",12703,14354.39],
  [3486,"Esentium Tinto Joven","Espana","750 ml.","13.5%",7275,8220.75],
  [3487,"Esentium Albarino","Espana","750 ml.","12.0%",11218,12676.34],
  [3488,"Campillo 57 Seleccion Especial","Espana","750 ml.","15.0%",27925,31555.25],
  [3489,"Campillo Gran Reserva","Espana","750 ml.","15.0%",21630,24441.90],
  [3490,"Campillo Reserva Coleccion","Espana","750 ml.","14.0%",14905,16842.65],
  [3491,"Campillo Crianza","Espana","750 ml.","15.0%",11055,12492.15],
  [3492,"Campillo Cuvee","Espana","750 ml.","14.0%",8910,10068.30],
  [3493,"Campillo El Nino Joven","Espana","750 ml.","14.0%",7135,8062.55],
  [3494,"Don Hugo Tinto","Espana","750 ml.","13.5%",3430,3875.90],
  [3495,"Don Hugo Blanco","Espana","750 ml.","11.0%",3430,3875.90],
  [3510,"Dry Sack Medium Dry","Espana","750 ml.","19.5%",11110,12554.30],
  [3581,"Romate Old Plus Pedro Ximenez","Espana","750 ml.","16.0%",65825,74382.25],
  [3585,"Romate Cream","Espana","750 ml.","17.0%",6555,7407.15],
  [3586,"Romate Pedro Ximenez","Espana","750 ml.","18.0%",9170,10362.10],
  [3620,"Vino Dulce Fortificado La Granja","Guatemala","750 ml.","13.0%",2600,2938.00],
  [3640,"Jam Jar Sweet Red Blend","Sudafrica","750 ml.","12.5%",10410,11763.30],
  [3641,"Jam Jar Sweet Shiraz","Sudafrica","750 ml.","12.5%",10410,11763.30],
  [3642,"Jam Jar Sweet White","Sudafrica","750 ml.","10.0%",10410,11763.30],
  [3643,"Jam Jar Sweet Blush","Sudafrica","750 ml.","10.0%",10410,11763.30],
  [3651,"Gazela Vinho Verde","Portugal","750 ml.","9.0%",6995,7904.35],
  [3652,"Mateus White","Portugal","750 ml.","10.0%",5860,6621.80],
  [3656,"Mateus Rose","Portugal","750 ml.","11.0%",5860,6621.80],
  [3658,"Mateus Rose","Portugal","375 ml.","11.0%",2930,3310.90],
  [3670,"Wolftrap Red Blend","Sudafrica","750 ml.","14.0%",7120,8045.60],
  [3671,"Wolftrap White Blend","Sudafrica","750 ml.","13.1%",7120,8045.60],
  [3672,"Wolftrap Rose Blend","Sudafrica","750 ml.","12.9%",7120,8045.60],
  [3673,"Chocolate Block","Sudafrica","750 ml.","14.5%",25215,28492.95],
  [3674,"Barista Black","Sudafrica","750 ml.","13.6%",14860,16791.80],
  [3675,"Barista Pinotage","Sudafrica","750 ml.","13.2%",10735,12130.55],
  [3677,"Robertson Cabernet Sauvignon","Sudafrica","750 ml.","13.0%",6385,7215.05],
  [3678,"Robertson Chenin Blanc","Sudafrica","750 ml.","13.0%",5350,6045.50],
  [3700,"Offley Ruby","Portugal","750 ml.","19.5%",11065,12503.45],
  [3705,"Offley Tawny","Portugal","750 ml.","19.5%",11065,12503.45],
  [3800,"Wente Charles Wetmore Cab Sauvignon","EE.UU.","750 ml.","13.5%",16915,19113.95],
  [3801,"Wente Southern Hills Cab Sauvignon","EE.UU.","750 ml.","13.5%",11455,12944.15],
  [3802,"Wente Sandstone Merlot","EE.UU.","750 ml.","13.5%",11455,12944.15],
  [3803,"Wente Beyer Ranch Zinfandel","EE.UU.","750 ml.","14.5%",11455,12944.15],
  [3811,"Redtree Cabernet Sauvignon","EE.UU.","750 ml.","13.5%",8040,9085.20],
  [3812,"Redtree Pinot Noir","EE.UU.","750 ml.","13.0%",8040,9085.20],
  [3814,"Wente Riva Ranch Pinot Noir","EE.UU.","750 ml.","14.5%",19380,21899.40],
  [3818,"Gnarly Head Old Vine Zinfandel","EE.UU.","750 ml.","14.5%",10175,11497.75],
  [3819,"Gnarly Head Cabernet Sauvignon","EE.UU.","750 ml.","13.5%",10175,11497.75],
  [3821,"Gnarly Head Pinot Noir","EE.UU.","750 ml.","13.5%",10175,11497.75],
  [3822,"Austin Hope Cabernet Sauvignon","EE.UU.","750 ml.","15.0%",52500,59325.00],
  [3823,"Troublemaker Red Blend","EE.UU.","750 ml.","14.5%",15500,17515.00],
  [3831,"Wente Louis Mel Sauvignon Blanc","EE.UU.","750 ml.","13.0%",11455,12944.15],
  [3832,"Wente Morning Fog Chardonnay","EE.UU.","750 ml.","13.5%",11455,12944.15],
  [3835,"Wente Riverbank Riesling","EE.UU.","750 ml.","12.5%",11970,13526.10],
  [3836,"Wente Small Lot Pinot Noir Rose","EE.UU.","750 ml.","13.0%",22700,25651.00],
  [3842,"Redtree Chardonnay","EE.UU.","750 ml.","13.5%",8040,9085.20],
  [3843,"Redtree Pinot Grigio","EE.UU.","750 ml.","12.5%",8040,9085.20],
  [3845,"Gnarly Head Chardonnay","EE.UU.","750 ml.","13.5%",10175,11497.75],
  [3846,"Sterling VC Cabernet Sauvignon","EE.UU.","750 ml.","13.5%",10535,11904.55],
  [3847,"Sterling VC Merlot","EE.UU.","750 ml.","14.5%",10535,11904.55],
  [3848,"Sterling VC Pinot Noir","EE.UU.","750 ml.","13.5%",10535,11904.55],
  [3849,"Sterling VC Chardonnay","EE.UU.","750 ml.","14.1%",10535,11904.55],
  [5000,"Hatsu Te Blanco Mangostino","Colombia","400 ml.","-",950,1073.50],
  [5001,"Hatsu Te Carambolo Flor de Loto","Colombia","400 ml.","-",950,1073.50],
  [5002,"Hatsu Te Azul Pomegranate","Colombia","400 ml.","-",950,1073.50],
  [5003,"Hatsu Te Rojo Pu-Erh","Colombia","400 ml.","-",950,1073.50],
  [5004,"Hatsu Te Negro Limonada","Colombia","400 ml.","-",950,1073.50],
  [5050,"Q Tonic","EE.UU.","198 ml.","-",980,1107.40],
  [5051,"Q Indian Tonic","EE.UU.","198 ml.","-",980,1107.40],
  [5052,"Q Club Soda","EE.UU.","198 ml.","-",980,1107.40],
  [5053,"Q Ginger Beer","EE.UU.","198 ml.","-",980,1107.40],
  [5055,"Q Grapefruit","EE.UU.","198 ml.","-",980,1107.40],
  [5059,"Goslings Peach Ginger Beer","EE.UU.","355 ml.","-",925,1045.25],
  [5060,"Goslings Ginger Beer","EE.UU.","355 ml.","-",925,1045.25],
  [5061,"Goslings Diet Ginger Beer","EE.UU.","355 ml.","-",925,1045.25],
];

const order={};
function fmt(n){return 'CRC '+n.toLocaleString('es-CR',{minimumFractionDigits:2,maximumFractionDigits:2});}
function fmtN(n){return n.toLocaleString('es-CR',{minimumFractionDigits:2,maximumFractionDigits:2});}
function norm(s){return s.toLowerCase().normalize('NFD').replace(/[\u0300-\u036f]/g,'');}

document.getElementById('searchInput').addEventListener('input',doSearch);

function doSearch(){
  const q=document.getElementById('searchInput').value.trim();
  const rl=document.getElementById('rl'), rt=document.getElementById('rt');
  if(!q){rl.innerHTML='Ingrese un término para buscar';rt.innerHTML='';return;}
  const nq=norm(q);
  const res=P.filter(p=>String(p[0]).startsWith(q)||norm(p[1]).includes(nq));
  rl.innerHTML=`<span>${res.length}</span> resultado${res.length!==1?'s':''} para "<strong>${q}</strong>"`;
  if(!res.length){rt.innerHTML='<div class="no-r">No se encontraron productos</div>';return;}
  let h=`<table class="pt"><thead><tr><th>COD</th><th>NOMBRE</th><th>PAÍS</th><th>ML</th><th>ALC.</th><th>SIN IVA</th><th>CON IVA</th><th>CANT.</th><th>SUBTOTAL</th></tr></thead><tbody>`;
  res.forEach(p=>{
    const[cod,nom,pais,ml,alc,sin,con]=p;
    const qty=order[cod]?order[cod].qty:'';
    const sub=order[cod]?fmt(order[cod].qty*con):'';
    h+=`<tr class="${order[cod]?'added':''}" id="row-${cod}">
      <td class="tc">${cod}</td><td class="tn">${nom}</td><td class="tp">${pais}</td>
      <td class="tp">${ml}</td><td class="tp">${alc}</td>
      <td class="tpr">${fmt(sin)}</td><td class="tpr iva">${fmt(con)}</td>
      <td><input class="qi" type="number" min="0" value="${qty}" placeholder="0" onchange="updQ(${cod},this.value)"></td>
      <td class="ts" id="sub-${cod}">${sub}</td>
    </tr>`;
  });
  h+='</tbody></table>';
  rt.innerHTML=h;
}

function updQ(cod,val){
  const qty=parseInt(val);
  const p=P.find(x=>x[0]==cod);
  if(!p)return;
  if(!val||qty<=0){
    delete order[cod];
    const r=document.getElementById(`row-${cod}`);
    if(r)r.classList.remove('added');
    document.getElementById(`sub-${cod}`).textContent='';
  }else{
    order[cod]={product:p,qty};
    const r=document.getElementById(`row-${cod}`);
    if(r)r.classList.add('added');
    document.getElementById(`sub-${cod}`).textContent=fmt(qty*p[6]);
  }
  renderOrder();
}

function renderOrder(){
  const c=document.getElementById('oi');
  const keys=Object.keys(order);
  if(!keys.length){
    c.innerHTML='<div class="oe">Aún no ha agregado productos.</div>';
    document.getElementById('tSin').textContent='CRC 0.00';
    document.getElementById('tCon').textContent='CRC 0.00';
    return;
  }
  let tS=0,tC=0,h='';
  keys.forEach(cod=>{
    const{product:p,qty}=order[cod];
    tS+=qty*p[5];tC+=qty*p[6];
    h+=`<div class="oi">
      <div class="oic">${p[0]}</div>
      <div>${p[1]}<br><span style="font-size:11px;color:var(--muted)">${p[3]} · ${p[2]}</span></div>
      <div class="oiq">× ${qty}</div>
      <div class="ois">${fmt(qty*p[5])}</div>
      <div class="oiv">${fmt(qty*p[6])}</div>
    </div>`;
  });
  c.innerHTML=h;
  document.getElementById('tSin').textContent=fmt(tS);
  document.getElementById('tCon').textContent=fmt(tC);
}

function clearOrder(){
  Object.keys(order).forEach(k=>delete order[k]);
  renderOrder();doSearch();
}

function generarPDF(){
  const keys=Object.keys(order);
  if(!keys.length){alert('El pedido está vacío.');return;}
  const{jsPDF}=window.jspdf;
  const doc=new jsPDF({orientation:'portrait',unit:'mm',format:'a4'});
  const W=doc.internal.pageSize.getWidth();
  const num=document.getElementById('clientNum').value||'—';
  const name=document.getElementById('clientName').value||'—';
  const date=document.getElementById('orderDate').value||new Date().toLocaleDateString('es-CR');
  const today=new Date().toLocaleDateString('es-CR');

  doc.setFillColor(26,18,9);doc.rect(0,0,W,28,'F');
  doc.setDrawColor(184,147,58);doc.setLineWidth(0.8);doc.line(0,28,W,28);
  doc.setTextColor(184,147,58);doc.setFontSize(22);doc.setFont('helvetica','bold');
  doc.text('Habla Bebidas',14,13);
  doc.setFontSize(8);doc.setFont('helvetica','normal');
  doc.setTextColor(212,196,154);doc.text('HOJA DE PEDIDO',14,21);

  doc.setFillColor(242,234,216);doc.rect(14,33,W-28,18,'F');
  doc.setDrawColor(212,196,154);doc.setLineWidth(0.3);doc.rect(14,33,W-28,18,'S');
  doc.setTextColor(138,122,90);doc.setFontSize(7);doc.setFont('helvetica','bold');
  doc.text('N° DE CLIENTE',18,39);doc.text('NOMBRE / NEGOCIO',74,39);doc.text('FECHA',155,39);
  doc.setTextColor(26,18,9);doc.setFontSize(10);doc.setFont('helvetica','normal');
  doc.text(num,18,47);doc.text(name,74,47);doc.text(date,155,47);

  let tS=0,tC=0;
  const rows=keys.map(cod=>{
    const{product:p,qty}=order[cod];
    const s=qty*p[5],c=qty*p[6];tS+=s;tC+=c;
    return[String(p[0]),p[1]+' '+p[3],String(qty),fmtN(s),fmtN(c)];
  });

  doc.autoTable({
    startY:56,
    head:[['COD','PRODUCTO','CANT.','SIN IVA (CRC)','CON IVA (CRC)']],
    body:rows,theme:'grid',
    headStyles:{fillColor:[26,18,9],textColor:[232,201,122],fontSize:8,fontStyle:'bold'},
    columnStyles:{
      0:{cellWidth:14,fontSize:8,textColor:[138,122,90]},
      1:{fontSize:9},
      2:{cellWidth:13,halign:'center',fontSize:9},
      3:{cellWidth:32,halign:'right',fontSize:9},
      4:{cellWidth:32,halign:'right',fontSize:9,textColor:[45,90,39],fontStyle:'bold'},
    },
    alternateRowStyles:{fillColor:[250,246,238]},
    styles:{lineColor:[212,196,154],lineWidth:0.2,cellPadding:2.5,overflow:'linebreak'},
    margin:{left:14,right:14,bottom:18},
    pageBreak:'auto',
    didDrawPage:(data)=>{
      if(data.pageNumber>1){
        doc.setFillColor(26,18,9);doc.rect(0,0,W,14,'F');
        doc.setDrawColor(184,147,58);doc.setLineWidth(0.8);doc.line(0,14,W,14);
        doc.setTextColor(184,147,58);doc.setFontSize(11);doc.setFont('helvetica','bold');
        doc.text('Habla Bebidas',14,10);
        doc.setFontSize(7);doc.setFont('helvetica','normal');doc.setTextColor(212,196,154);
        doc.text(`${name} — ${num}  |  ${date}`,W-14,10,{align:'right'});
      }
      doc.setTextColor(180,180,180);doc.setFontSize(7);doc.setFont('helvetica','normal');
      doc.text(`Habla Bebidas — Generado el ${today} — Pag. ${data.pageNumber}`,W/2,290,{align:'center'});
    },
  });

  const fy=doc.lastAutoTable.finalY+6;
  doc.setFillColor(26,18,9);doc.rect(14,fy,W-28,22,'F');
  doc.setTextColor(138,122,90);doc.setFontSize(7);doc.setFont('helvetica','bold');
  doc.text('TOTAL SIN IVA',W-14-38,fy+8,{align:'right'});
  doc.text('TOTAL CON IVA',W-14,fy+8,{align:'right'});
  doc.setTextColor(232,201,122);doc.setFontSize(12);doc.setFont('helvetica','bold');
  doc.text('CRC '+fmtN(tS),W-14-38,fy+17,{align:'right'});
  doc.setTextColor(184,147,58);doc.setFontSize(15);
  doc.text('CRC '+fmtN(tC),W-14,fy+17,{align:'right'});

  const slug=(name||'pedido').replace(/\s+/g,'-').toLowerCase();
  doc.save(`habla-pedido-${slug}-${num}.pdf`);
}

document.getElementById('orderDate').value=new Date().toISOString().split('T')[0];
</script>
</body>
</html>
