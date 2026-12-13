from http.server import HTTPServer, SimpleHTTPRequestHandler
import os

os.chdir(os.path.dirname(__file__))

class Handler(SimpleHTTPRequestHandler):
    def log_message(self, format, *args):
        print("Visite :", self.address_string())

PORT = 8000
print(f"Site lancé sur : http://localhost:{PORT}")
print("Ouvre ce lien dans ton navigateur")
HTTPServer(("0.0.0.0", PORT), Handler).serve_forever()
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Signaler un abus WhatsApp</title>
<style>
body{font-family:Arial;background:#0b141a;color:white;margin:0;padding:20px}
.box{max-width:480px;margin:auto;background:#111b21;padding:20px;border-radius:15px}
h2{color:#25D366;text-align:center}
input,select,textarea{width:100%;padding:12px;margin:8px 0;border-radius:8px;border:none;box-sizing:border-box}
textarea{height:100px}
#timer{font-size:28px;text-align:center;color:#FFD700;margin:15px 0;font-weight:bold}
button{width:100%;padding:14px;background:#25D366;color:white;border:none;border-radius:10px;font-size:16px;font-weight:bold}
button:disabled{background:gray}
.warning{background:#3a2a00;padding:10px;border-radius:8px;font-size:13px;margin-bottom:15px}
.success{display:none;background:#00a884;padding:15px;border-radius:10px;text-align:center;margin-top:15px}
</style>
</head>
<body>
<div class="box">
<h2>🚨 Signaler un abus WhatsApp</h2>
<div class="warning">
⚠️ Utilise ce formulaire uniquement si tu as <b>réellement subi</b> un abus : harcèlement, arnaque, menaces, spam. Un faux signalement peut bloquer un innocent.
</div>

<label>Numéro 【entity-WhatsApp¦canonical_name=WhatsApp】 abusif (avec indicatif)</label>
<input type="tel" id="numero" placeholder="Ex: +241 07 44 42 186" required>

<label>Type d'abus</label>
<select id="type">
<option>Harcèlement / Menaces</option>
<option>Arnaque / Faux investissement</option>
<option>Spam / Publicité abusive</option>
<option>Contenu sexuel non désiré</option>
<option>Usurpation d'identité</option>
<option>Autre</option>
</select>

<label>Preuve / Description</label>
<textarea id="desc" placeholder="Décris ce qui s'est passé, date, captures d'écran que tu as..."></textarea>

<div id="timer">Veuillez patienter : 10s</div>

<button id="btn" disabled>ENVOYER LE SIGNALEMENT</button>

<div class="success" id="success">
✅ Signalement préparé !<br><br>
Tu vas être redirigé vers le signalement officiel WhatsApp.<br>
N'oublie pas de aussi : Bloquer > Signaler dans WhatsApp.
</div>
</div>

<script>
let temps = 10;
let btn = document.getElementById("btn");
let timer = document.getElementById("timer");

let compte = setInterval(function(){
    temps--;
    timer.textContent = "Veuillez patienter : " + temps + "s";
    if(temps <= 0){
        clearInterval(compte);
        timer.textContent = "✅ Tu peux envoyer maintenant";
        btn.disabled = false;
    }
}, 1000);

btn.onclick = function(){
    let numero = document.getElementById("numero").value;
    let type = document.getElementById("type").value;
    let desc = document.getElementById("desc").value;

    if(numero.length < 8){
        alert("Mets un numéro complet avec indicatif");
        return;
    }

    // On prépare le message pour WhatsApp officiel
    let message = "SIGNALEMENT ABUS WHATSAPP%0A%0ANuméro signalé: " + encodeURIComponent(numero) + "%0AType: " + encodeURIComponent(type) + "%0ADescription: " + encodeURIComponent(desc);

    document.getElementById("success").style.display = "block";

    // Redirection vers le centre d'aide WhatsApp après 2s
    setTimeout(function(){
        window.open("https://www.whatsapp.com/contact/?subject=messenger", "_blank");
    }, 2000);
}
</script>
</body>
</html>
