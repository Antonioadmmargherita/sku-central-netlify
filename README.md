<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>SKU Central – Netlify</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    :root { --primary:#007bff;--danger:#dc3545; }
    *{box-sizing:border-box;font-family:Arial,Helvetica,sans-serif}
    body{margin:0;padding:20px;background:#f5f5f5}
    .container{max-width:960px;margin:auto;background:#fff;padding:20px;border-radius:8px;box-shadow:0 2px 8px rgba(0,0,0,.1)}
    h1{margin-top:0;text-align:center}
    .grid{display:grid;grid-template-columns:1fr 1fr;gap:20px}
    label{font-weight:bold;margin-top:10px;display:block}
    input[type=text],input[type=search]{width:100%;padding:8px;margin-top:4px;border:1px solid #ccc;border-radius:4px}
    button{padding:8px 14px;margin-top:8px;border:none;border-radius:4px;cursor:pointer}
    .btn-primary{background:var(--primary);color:#fff}
    .btn-danger{background:var(--danger);color:#fff}
    .btn-small{font-size:12px}
    .card{border:1px solid #ddd;padding:12px;margin:10px 0;border-radius:6px;background:#fafafa}
    .var{display:flex;justify-content:space-between;align-items:center;margin:4px 0;padding:6px;background:#fff;border-left:4px solid var(--primary)}
    details summary{cursor:pointer;font-weight:bold}
  </style>
</head>
<body>
  <div class="container">
    <h1>Gestão de SKU – Pai & Variações</h1>

    <!-- Configuração do token -->
    <details>
      <summary>🔐 Configurar Gist Token (única vez)</summary>
      <label>GitHub Token:</label>
      <input type="password" id="tokenInput" placeholder="ghp_xxxxxxxxxxxx">
      <label>Gist ID (deixe em branco na 1ª vez):</label>
      <input type="text" id="gistIdInput" placeholder="Opcional">
      <button class="btn-primary" onclick="salvarToken()">Salvar & Conectar</button>
    </details>

    <hr>

    <!-- CADASTRO -->
    <section class="grid">
      <div>
        <label>SKU Pai:</label>
        <input id="skuPai" placeholder="ex: 304" maxlength="20">
        <label>Descrição do Produto:</label>
        <input id="descPai" placeholder="Descrição principal" maxlength="100">
        <button class="btn-primary" onclick="salvarSkuPai()">Salvar / Atualizar</button>
      </div>
      <div>
        <label>SKU Variação:</label>
        <input id="skuVar" placeholder="ex: 304-01" maxlength="20">
        <label>Descrição da variação:</label>
        <input id="descVar" placeholder="ex: preto 34" maxlength="100">
        <button class="btn-primary" onclick="adicionarVariacao()">Adicionar</button>
      </div>
    </section>

    <!-- PESQUISA -->
    <label>Pesquisar SKU Pai:</label>
    <input id="search" onkeyup="filtrar()" placeholder="Digite aqui...">

    <!-- LISTA -->
    <div id="lista"></div>
  </div>

  <script>
    const TOKEN_KEY = 'gist_token';
    const GIST_ID_KEY = 'gist_id';

    let token = localStorage.getItem(TOKEN_KEY);
    let gistId = localStorage.getItem(GIST_ID_KEY);
    let dados = {};

    const skuPaiEl = document.getElementById('skuPai');
    const descPaiEl = document.getElementById('descPai');
    const skuVarEl = document.getElementById('skuVar');
    const descVarEl = document.getElementById('descVar');
    const searchEl = document.getElementById('search');
    const listaEl = document.getElementById('lista');

    // ---- Token / Gist ----
    async function salvarToken() {
      token = document.getElementById('tokenInput').value.trim();
      gistId = document.getElementById('gistIdInput').value.trim();
      if (!token) return alert('Token obrigatório.');
      localStorage.setItem(TOKEN_KEY, token);
      localStorage.setItem(GIST_ID_KEY, gistId);
      await carregarDados();
    }

    async function api(url, method = 'GET', body = null) {
      const res = await fetch(url, {
        method,
        headers: { Authorization: `token ${token}`, 'Content-Type': 'application/json' },
        body: body ? JSON.stringify(body) : undefined
      });
      return res.json();
    }

    async function carregarDados() {
      if (!token) return;
      if (!gistId) {
        const res = await api('https://api.github.com/gists', 'POST', {
          description: 'SKU Central', public: false,
          files: { 'sku.json': { content: JSON.stringify({}) } }
        });
        gistId = res.id;
        localStorage.setItem(GIST_ID_KEY, gistId);
      }
      const res = await api(`https://api.github.com/gists/${gistId}`);
      const conteudo = res.files['sku.json'].content;
      dados = JSON.parse(conteudo);
      render();
    }

    async function persistir() {
      if (!token || !gistId) return;
      await api(`https://api.github.com/gists/${gistId}`, 'PATCH', {
        files: { 'sku.json': { content: JSON.stringify(dados, null, 2) } }
      });
    }

    // ---- Negócio ----
    function salvarSkuPai() {
      const pai = skuPaiEl.value.trim().toUpperCase();
      const desc = descPaiEl.value.trim();
      if (!pai) return alert('SKU pai obrigatório.');
      dados[pai] = dados[pai] || { desc: '', variacoes: [], criado: Date.now() };
      dados[pai].desc = desc;
      persistir(); render(); skuPaiEl.value=''; descPaiEl.value='';
    }

    function adicionarVariacao() {
      const pai = skuPaiEl.value.trim().toUpperCase();
      const sku = skuVarEl.value.trim().toUpperCase();
      const desc = descVarEl.value.trim();
      if (!pai || !sku) return alert('Preencha SKU pai e variação.');
      if (!dados[pai]) dados[pai] = { desc: '', variacoes: [], criado: Date.now() };
      dados[pai].variacoes = dados[pai].variacoes.filter(v => v.sku !== sku);
      dados[pai].variacoes.push({ sku, desc, criado: Date.now() });
      persistir(); render(); skuVarEl.value=''; descVarEl.value='';
    }

    function render() {
      const termo = searchEl.value.trim().toUpperCase();
      listaEl.innerHTML = '';
      Object.keys(dados)
        .filter(p => p.includes(termo))
        .sort((a,b)=>dados[a].criado-dados[b].criado)
        .forEach(pai=>{
          const card = document.createElement('div'); card.className='card';
          let html = `<div style="display:flex;justify-content:space-between;align-items:center;"><div><strong>${pai}</strong> – ${dados[pai].desc}</div><div><button class="btn-primary btn-small" onclick="editarPai('${pai}')">✏️</button><button class="btn-danger btn-small" onclick="removerPai('${pai}')">🗑️</button></div></div>`;
          if(dados[pai].variacoes.length){
            html+='<div style="margin-top:8px;font-weight:bold;">Variações:</div>';
            dados[pai].variacoes.sort((a,b)=>a.criado-b.criado).forEach(v=>{
              html+=`<div class="var">${v.sku} – ${v.desc}<button class="btn-danger btn-small" onclick="removerVar('${pai}','${v.sku}')">🗑️</button></div>`;
            });
          }
          card.innerHTML=html; listaEl.appendChild(card);
        });
    }
    function editarPai(pai){skuPaiEl.value=pai;descPaiEl.value=dados[pai].desc;}
    function removerPai(pai){if(!confirm(`Excluir ${pai}?`))return; delete dados[pai];persistir();render();}
    function removerVar(pai,sku){if(!confirm(`Excluir ${sku}?`))return;dados[pai].variacoes=dados[pai].variacoes.filter(v=>v.sku!==sku);persistir();render();}
    function filtrar(){render();}
    if(token&&gistId) carregarDados();
  </script>
</body>
</html>
