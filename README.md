# IGLESIA-THE-WORD-COMMUNITY-CHURCH
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Conéctate con Nosotros | The Word Community Church</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
  <style>
    :root{
      --red:#b3001b;
      --redDark:#6d0013;
      --bg:#ffffff;
      --ink:#121212;
      --muted:#666;
      --radius:22px;
      --shadow:0 18px 40px rgba(0,0,0,.25);
      --maxw:920px;
      --gap:16px;
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family: Inter, system-ui, -apple-system, Segoe UI, Roboto, Arial, "Noto Sans";
      color:#fff;
      background:
        linear-gradient(180deg, var(--red) 0%, var(--redDark) 100%);
      min-height:100%;
      display:flex; flex-direction:column;
    }
    header,.footer,main{width:100%}
    .wrap{max-width:var(--maxw); margin:0 auto; padding: clamp(14px, 4vw, 28px)}
    header .brand{display:flex; align-items:center; gap:12px}
    .logo{
      width:44px; height:44px; border-radius:10px;
      background:#fff1; display:grid; place-items:center; font-weight:800;
      box-shadow:inset 0 0 0 1px rgba(255,255,255,.28);
    }
    .church{font:800 18px/1 Montserrat, Inter, sans-serif; letter-spacing:.02em; text-transform:uppercase}
    .card{
      background: var(--bg);
      color: var(--ink);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: clamp(18px, 3vw, 30px);
      margin-top: clamp(10px, 2.5vw, 18px);
    }
    .kicker{color: var(--red); font:800 18px/1.1 Montserrat, Inter, sans-serif; letter-spacing:.08em; text-align:center}
    .title{font:800 clamp(28px, 6vw, 54px)/1.05 Montserrat, Inter, sans-serif; text-transform:uppercase; text-align:center; margin:.25rem 0 0.5rem}
    .subtitle{color:var(--muted); text-align:center; margin:0 0 1.2rem}
    form{display:grid; gap: clamp(12px, 1.8vw, 18px)}
    .row{display:grid; gap:var(--gap)}
    label{font-weight:600; display:block; margin-bottom:6px}
    input[type=text], input[type=tel], textarea{
      width:100%; background:#fff; color:#111; border:1px solid #e6e6e6; border-radius:14px;
      padding:14px 16px; font: 500 16px/1.3 Inter, sans-serif; outline:none;
    }
    textarea{min-height:140px; resize:vertical}
    .group{padding:14px; border:1px solid #eee; border-radius:16px; background:#fafafa}
    .group legend{font-weight:800; margin-bottom:8px}
    .checks{display:grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap:10px 18px}
    .check{display:flex; align-items:center; gap:10px}
    .check input{transform:scale(1.2)}
    .inline{display:flex; align-items:center; gap:10px}
    .muted{color:var(--muted); font-size:14px}
    .btn{
      appearance:none; border:0; cursor:pointer;
      background:linear-gradient(180deg, var(--red) 0%, var(--redDark) 100%);
      color:#fff; font: 800 16px/1 Inter, sans-serif; padding:14px 18px;
      border-radius:14px; box-shadow:0 6px 18px rgba(179,0,27,.35);
    }
    .success,.error{display:none; padding:12px 14px; border-radius:12px; font-weight:600}
    .success{background:#e7f8ee; color:#0f7a3b}
    .error{background:#fdecec; color:#a1000f}
    footer.footer .wrap{display:flex; justify-content:space-between; gap:12px; align-items:center; color:#fff; opacity:.9; font-size:14px}
    @media (min-width:720px){
      .row.two{grid-template-columns:1fr 1fr}
    }
  </style>
</head>
<body>
  <header>
    <div class="wrap">
      <div class="brand">
        <div class="logo">TW</div>
        <div class="church">The Word Community Church</div>
      </div>
    </div>
  </header>

  <main>
    <div class="wrap">
      <div class="card">
        <div class="kicker">Conéctate</div>
        <div class="title">Con Nosotros</div>
        <p class="subtitle">Gracias por visitarnos. Por favor completa esta tarjeta para mantenernos en contacto contigo y tu familia.</p>

        <form id="connectForm" action="#" method="POST">
          <input type="hidden" name="_subject" value="Nueva Tarjeta de Conexión - The Word" />

          <div class="row two">
            <div>
              <label for="nombre">Nombre completo *</label>
              <input id="nombre" name="Nombre" type="text" required />
            </div>
            <div>
              <label for="telefono">Teléfono *</label>
              <input id="telefono" name="Teléfono" type="tel" required />
            </div>
          </div>

          <div>
            <label for="familia">Mi familia (Nombre / Relación / Edad)</label>
            <textarea id="familia" name="Mi familia" placeholder="Ejemplo: Ana – esposa – 32 | Mateo – hijo – 8"></textarea>
          </div>

          <fieldset class="group">
            <legend>Hoy soy…</legend>
            <div class="checks">
              <label class="check"><input type="checkbox" name="Hoy soy" value="Soy miembro de la iglesia"> Soy miembro de la iglesia</label>
              <label class="check"><input type="checkbox" name="Hoy soy" value="Soy invitado frecuente"> Soy invitado frecuente</label>
              <label class="check"><input type="checkbox" name="Hoy soy" value="Segunda vez"> Segunda vez</label>
              <label class="check"><input type="checkbox" name="Hoy soy" value="Primera vez que asisto"> Primera vez que asisto</label>
            </div>
          </fieldset>

          <fieldset class="group">
            <legend>Estoy interesado en…</legend>
            <div class="checks">
              <label class="check"><input type="checkbox" name="Interés" value="Ser bautizado"> Ser bautizado</label>
              <label class="check"><input type="checkbox" name="Interés" value="Unirme a un grupo pequeño"> Unirme a un grupo pequeño</label>
              <label class="check"><input type="checkbox" name="Interés" value="Servir como voluntario"> Servir como voluntario</label>
              <label class="check"><input type="checkbox" name="Interés" value="Hablar con un pastor / líder"> Hablar con un pastor / líder</label>
            </div>
          </fieldset>

          <fieldset class="group">
            <legend>Me gustaría más información acerca de…</legend>
            <div class="checks">
              <label class="check"><input type="checkbox" name="Más información" value="Hombres"> Hombres</label>
              <label class="check"><input type="checkbox" name="Más información" value="Mujeres"> Mujeres</label>
              <label class="check"><input type="checkbox" name="Más información" value="Jóvenes"> Jóvenes</label>
              <label class="check"><input type="checkbox" name="Más información" value="Niños"> Niños</label>
            </div>
            <div class="row" style="margin-top:10px">
              <div class="inline">
                <label for="otros" style="margin:0; font-weight:600">Otros</label>
                <input id="otros" name="Otros" type="text" placeholder="Especifica aquí (opcional)" />
              </div>
            </div>
          </fieldset>

          <div>
            <label for="notas">Notas / Peticiones / Agradecimientos</label>
            <textarea id="notas" name="Notas / Peticiones / Agradecimientos" placeholder="Escribe tus peticiones, agradecimientos o comentarios aquí..."></textarea>
          </div>

          <button class="btn" type="submit">Enviar tarjeta</button>

          <p class="muted">Al enviar, aceptas que nos comuniquemos contigo para dar seguimiento.</p>

          <div id="success" class="success">🙌 ¡Gracias por conectarte con nosotros! Te contactaremos pronto.</div>
          <div id="error" class="error">⚠️ Ocurrió un error al enviar. Inténtalo de nuevo.</div>
        </form>
      </div>
    </div>
  </main>

  <footer class="footer">
    <div class="wrap">
      <span>© The Word Community Church</span>
      <span>¿Necesitas ayuda? Escríbenos por WhatsApp.</span>
    </div>
  </footer>

  <script>
    const form = document.getElementById('connectForm');
    const success = document.getElementById('success');
    const errorMsg = document.getElementById('error');

    form.addEventListener('submit', (e) => {
      e.preventDefault();
      success.style.display = 'block';
      errorMsg.style.display = 'none';
      form.reset();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    });
  </script>
</body>
</html>
