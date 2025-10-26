# Sase-Refrigeracao
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Sabe Refrigeração — Serviços de Refrigeração</title>
  <meta name="description" content="Higienização, manutenção e instalação de ar-condicionado. Itaguaí - RJ. Contato: (21) 98136-8506">
  <style>
    :root {
      --blue: #023e8a;
      --cyan: #00b4d8;
      --accent: #0077b6;
      --bg: #071033;
      --card: #ffffff;
      --text: #e6f0ff;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: Arial, Helvetica, sans-serif;
      background: linear-gradient(180deg,var(--bg),#06203a);
      color: var(--text);
      line-height: 1.6;
    }

    header {
      padding: 30px 20px;
      text-align: center;
      position: relative;
    }

    .logo { max-width: 220px; margin: 0 auto 12px; }
    .logo-placeholder {
      width: 160px;
      height: 60px;
      background: linear-gradient(90deg,#ffffff10,#ffffff05);
      border-radius: 6px;
      display: flex;
      align-items: center;
      justify-content: center;
      color: #fff;
      margin: 0 auto 12px;
      font-weight: 700;
    }

    .company { font-size: 28px; font-weight: 700; letter-spacing: 1px; }
    .slogan { color: #bcd; margin-top: 6px; }

    main { max-width: 980px; margin: 20px auto; padding: 24px; }

    .card {
      background: rgba(255,255,255,0.06);
      padding: 20px;
      border-radius: 12px;
      margin-bottom: 20px;
      transition: transform 0.3s, box-shadow 0.3s;
    }

    .card:hover {
      transform: translateY(-3px);
      box-shadow: 0 8px 20px rgba(0,0,0,0.3);
    }

    h2 { color: var(--text); margin-bottom: 12px; }

    .services { display: grid; grid-template-columns: repeat(auto-fit,minmax(200px,1fr)); gap: 12px; }
    .service { background: rgba(255,255,255,0.03); padding: 12px; border-radius: 8px; }

    .contact { display: flex; flex-wrap: wrap; gap: 12px; align-items: center; margin-top: 10px; }
    .phone { background: linear-gradient(90deg,var(--accent),var(--cyan)); padding: 10px 14px; border-radius: 8px; font-weight: 700; }
    .whatsapp { background: #25d366; color: #012; padding: 10px 14px; border-radius: 8px; text-decoration: none; font-weight: 700; }
    .cta { display: inline-block; background: var(--cyan); color: #002; border-radius: 8px; padding: 10px 14px; font-weight: 700; text-decoration: none; }

    .qr-wrap { display: flex; gap: 12px; align-items: center; flex-wrap: wrap; margin-top: 12px; }
    .qr { background: #fff; padding: 8px; border-radius: 6px; }
    .form-group { margin-bottom: 12px; }
    input, textarea {
      width: 100%;
      padding: 10px;
      border-radius: 6px;
      border: none;
      font-size: 14px;
    }
    button {
      background: var(--cyan);
      color: #002;
      border: none;
      padding: 12px 20px;
      border-radius: 8px;
      font-weight: 700;
      cursor: pointer;
    }

    footer { padding: 18px; text-align: center; color: #bcd; font-size: 14px; }

    @media (max-width:600px){
      .company{ font-size:22px; }
      .logo{ max-width:160px; }
    }
  </style>
</head>
<body>
  <header>
    <img src="logo.png" alt="Sabe Refrigeração - logo" class="logo" onerror="this.style.display='none'">
    <div class="logo-placeholder" id="logoPlaceholder">Sabe Refrigeração</div>
    <div class="company">Sabe Refrigeração</div>
    <div class="slogan">Cuidando do seu conforto com qualidade</div>
  </header>

  <main>
    <!-- SOBRE -->
    <section class="card">
      <h2>Sobre</h2>
      <p>Empresa localizada em Itaguaí - RJ. Especializada em higienização, manutenção e instalação de sistemas de ar-condicionado para residências, comércios e frotas.</p>
      <div class="contact">
        <div class="phone">Tel/WhatsApp: <a href="tel:+5521981368506" style="color:inherit;text-decoration:none">(21) 98136-8506</a></div>
        <a class="whatsapp" href="https://api.whatsapp.com/send?phone=5521981368506" target="_blank">Abrir WhatsApp</a>
        <a class="cta" href="#contato">Solicitar Orçamento</a>
      </div>
    </section>

    <!-- SERVIÇOS -->
    <section class="card">
      <h2>Serviços</h2>
      <div class="services">
        <div class="service">• Higienização de ar-condicionado (mini-split, janela, cassete)</div>
        <div class="service">• Instalação e desinstalação de equipamentos</div>
        <div class="service">• Manutenção preventiva e corretiva</div>
        <div class="service">• Recarga de gás e verificação de vazamentos</div>
        <div class="service">• Limpeza e sanitização de dutos</div>
        <div class="service">• Troca de filtros anti-pólen / HEPA</div>
      </div>
    </section>

    <!-- CERTIFICADO -->
    <section class="card" id="certificado">
      <h2>Certificado de Higienização</h2>
      <p>Após cada serviço emitimos um certificado que confirma os itens higienizados, produtos utilizados e a assinatura técnica. Este certificado pode ser impresso e ficará registrado com o QR Code que leva à página do serviço.</p>
      <div class="qr-wrap">
        <div class="qr">
          <img id="qrImg" alt="QR code para este site" width="160" height="160">
        </div>
        <div>
          <p>Aponte a câmera do celular para abrir a página do certificado.</p>
          <p style="margin:6px 0 0;color:#bcd;font-size:13px">URL pública: <span id="publicUrl">(será seu domínio)</span></p>
        </div>
      </div>
    </section>

    <!-- FORMULÁRIO DE CONTATO -->
    <section class="card" id="contato">
      <h2>Contato</h2>
      <p>Rua / Endereço: Itaguaí - RJ (substitua pelo endereço completo)</p>
      <p>E-mail: <a href="mailto:contato@saberefrigeracao.com.br" style="color:inherit">contato@saberefrigeracao.com.br</a></p>
      <p>Telefone/WhatsApp: <a href="tel:+5521981368506" style="color:inherit">(21) 98136-8506</a></p>

      <form id="contactForm">
        <div class="form-group">
          <input type="text" id="name" placeholder="Seu nome" required>
        </div>
        <div class="form-group">
          <input type="text" id="phone" placeholder="Seu telefone/WhatsApp" required>
        </div>
        <div class="form-group">
          <textarea id="message" rows="4" placeholder="Mensagem" required></textarea>
        </div>
        <button type="submit">Enviar via WhatsApp</button>
      </form>
    </section>
  </main>

  <footer>
    © <span id="year"></span> Sabe Refrigeração — Itaguaí, RJ • Desenvolvido por você
  </footer>

  <script>
    // Preenche ano
    document.getElementById('year').textContent = new Date().getFullYear();

    // Preenche URL pública
    var publicUrlEl = document.getElementById('publicUrl');
    if(location.hostname && location.hostname !== ''){
      publicUrlEl.textContent = location.href;
    } else {
      publicUrlEl.textContent = 'REPLACE_WITH_YOUR_SITE_URL';
    }

    // QR code
    var qr = document.getElementById('qrImg');
    try {
      var target = location.href;
      if(!location.hostname || location.hostname==='') target = 'https://REPLACE_WITH_YOUR_SITE_URL';
      qr.src = 'https://chart.googleapis.com/chart?chs=400x400&cht=qr&chl='+encodeURIComponent(target)+'&choe=UTF-8';
    } catch(e) {
      qr.alt='QR não disponível';
    }

    // Oculta placeholder se logo existir
    var img = document.querySelector('img[alt="Sabe Refrigeração - logo"]');
    img && img.addEventListener('error', function(){document.getElementById('logoPlaceholder').style.display='flex'});
    if(img && img.complete && img.naturalWidth>0){document.getElementById('logoPlaceholder').style.display='none'}

    // Formulário envia para WhatsApp
    document.getElementById('contactForm').addEventListener('submit', function(e){
      e.preventDefault();
      var name = encodeURIComponent(document.getElementById('name').value);
      var phone = encodeURIComponent(document.getElementById('phone').value);
      var message = encodeURIComponent(document.getElementById('message').value);
      var text = `Olá, meu nome é ${name}.%0ATelefone: ${phone}%0AMensagem: ${message}`;
      window.open(`https://api.whatsapp.com/send?phone=5521981368506&text=${text}`, '_blank');
    });
  </script>
</body>
</html>
