# Vínculo do Checklist de Visita Multi no ISBAR Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Permitir que o ISBAR (`site/index.html`) leia os campos em comum (nome, idade/DN, diagnósticos, pendências e dispositivos) a partir do arquivo `.json` salvo pelo Checklist de Visita Multiprofissional (`site/checklist-visita-multi.html`), espelhando o vínculo de leitura que já existe hoje na direção contrária (ISBAR → Checklist).

**Architecture:** Réplica, em `site/index.html`, do bloco `isbarFonte*` já existente e validado em `site/checklist-visita-multi.html` (File System Access API + IndexedDB para guardar o handle do arquivo escolhido + botões de vincular/atualizar/desvincular/retomar na toolbar), renomeado para `checklistFonte*` e com o mapeamento de campos invertido (`CHECKLIST_PARA_ISBAR`). É leitura apenas — o ISBAR nunca escreve no arquivo do Checklist. Reaproveita as funções de estado já existentes no ISBAR (`sincronizarDetalhes`, `atualizarVisibilidadeLeitosVazios`, `salvarEstadoTudo`) em vez de duplicar lógica.

**Tech Stack:** HTML/CSS/JS vanilla (sem dependências, sem framework, sem build). Não há framework de testes no projeto — a verificação é manual, via navegador (Playwright), abrindo os arquivos diretamente (`file://.../site/index.html` e `file://.../site/checklist-visita-multi.html`).

## Global Constraints

- O ISBAR nunca escreve no arquivo `.json` do Checklist — só lê (spec, "Não-objetivos").
- Sem sincronização em tempo real/rede — leitura sob demanda de um arquivo local escolhido pelo usuário, sem servidor (spec, "Não-objetivos").
- O mecanismo já existente ISBAR → Checklist não muda (spec, "Não-objetivos").
- Não sincronizar os campos de detalhe de inserção de dispositivo (`disp_*_insercao` no Checklist / `disp_*_val` no ISBAR, exceto `disp_outro_val` que é comum) — cada um tem semântica própria por formulário (spec, "Não-objetivos").
- Os botões novos só aparecem em navegadores com File System Access API (`'showOpenFilePicker' in window`) — mesmo comportamento já existente no Checklist (spec, "Compatibilidade").
- Mapeamento de campos exato (spec, seção "Mecanismo"):
  ```js
  const CHECKLIST_PARA_ISBAR = {
    paciente: 'nome',
    dn: 'idadeDN',
    diagnosticos: 'diagnosticos',
    pendencias: 'pendencias',
    disp_cvc: 'disp_cvc',
    disp_tot: 'disp_tot',
    disp_svd: 'disp_svd',
    disp_sne: 'disp_sne',
    disp_sng: 'disp_sng',
    disp_shiley: 'disp_shiley',
    disp_tenkhoff: 'disp_tenkhoff',
    disp_outro: 'disp_outro',
    disp_outro_val: 'disp_outro_val',
  };
  ```
- IDs dos elementos novos (spec, seção "Mecanismo"): `checklist-fonte-vincular-btn`, `checklist-fonte-retomar-btn`, `checklist-fonte-atualizar-btn`, `checklist-fonte-desvincular-btn`, `checklist-fonte-status`, `checklist-fonte-erro`.
- IndexedDB do vínculo: banco `hemoam-isbar-checklist-fonte`, store `handles`, chave `checklist-fonte-arquivo` (spec, seção "Mecanismo").

---

## Task 1: Botões da toolbar no ISBAR (estrutura, ocultos por padrão)

**Files:**
- Modify: `site/index.html` (bloco `<style>`, toolbar HTML)

**Interfaces:**
- Produces: elementos DOM `#checklist-fonte-vincular-btn`, `#checklist-fonte-retomar-btn`, `#checklist-fonte-atualizar-btn`, `#checklist-fonte-desvincular-btn`, `#checklist-fonte-status`, `#checklist-fonte-erro` (todos com `style="display:none"` inicialmente — a Task 2 é quem os liga a comportamento e alterna a visibilidade).

- [ ] **Step 1: Adicionar CSS dos spans de status/erro**

Em `site/index.html`, logo depois da regra `.toolbar-actions { ... }` (por volta da linha 78) e antes de `.sheet-wrap { ... }`, adicionar:

```css
  #checklist-fonte-status {
    font-size: 12px;
    opacity: 0.9;
  }
  #checklist-fonte-erro {
    font-size: 12px;
    font-weight: 700;
    color: #ffd166;
  }
```

- [ ] **Step 2: Adicionar os botões e spans na toolbar**

Substituir o bloco `.toolbar-actions` (por volta da linha 341-347):

```html
  <div class="toolbar-actions">
    <button type="button" id="save-btn">Salvar dados (.json)</button>
    <button type="button" id="load-btn">Carregar dados (.json)</button>
    <input type="file" id="load-input" accept="application/json,.json" style="display:none">
    <button type="button" id="toggle-vazios-btn">Ocultar leitos vazios</button>
    <button type="button" id="print-btn">Imprimir / Salvar PDF</button>
  </div>
```

por:

```html
  <div class="toolbar-actions">
    <button type="button" id="save-btn">Salvar dados (.json)</button>
    <button type="button" id="load-btn">Carregar dados (.json)</button>
    <input type="file" id="load-input" accept="application/json,.json" style="display:none">
    <button type="button" id="checklist-fonte-vincular-btn" style="display:none">Vincular arquivo do Checklist</button>
    <button type="button" id="checklist-fonte-retomar-btn" style="display:none">Clique para atualizar dados do Checklist</button>
    <button type="button" id="checklist-fonte-atualizar-btn" style="display:none">Atualizar dados do Checklist</button>
    <button type="button" id="checklist-fonte-desvincular-btn" style="display:none">Desvincular Checklist</button>
    <span id="checklist-fonte-status" style="display:none"></span>
    <span id="checklist-fonte-erro" style="display:none"></span>
    <button type="button" id="toggle-vazios-btn">Ocultar leitos vazios</button>
    <button type="button" id="print-btn">Imprimir / Salvar PDF</button>
  </div>
```

- [ ] **Step 3: Verificar manualmente no navegador**

Abrir `file:///Users/felipebarbosa/Desktop/Claude/Hemoam/site/index.html` (ex: via Playwright):

1. Confirmar que a toolbar aparece exatamente como antes — nenhum botão novo visível (todos `display:none`).
2. Confirmar que "Salvar dados (.json)", "Carregar dados (.json)", "Ocultar leitos vazios" e "Imprimir / Salvar PDF" continuam funcionando normalmente.
3. Abrir o DevTools/console e rodar `document.getElementById('checklist-fonte-vincular-btn')` — confirmar que retorna o elemento (existe no DOM, só está oculto).

Expected: todos os itens acima conferem, sem erros no console.

- [ ] **Step 4: Commit**

```bash
cd "/Users/felipebarbosa/Desktop/Claude/Hemoam/site"
git add index.html
git commit -m "Adiciona botões (ocultos) do vínculo com o Checklist na toolbar do ISBAR"
```

---

## Task 2: Vínculo de leitura Checklist → ISBAR (lógica)

**Files:**
- Modify: `site/index.html` (bloco `<script>`)

**Interfaces:**
- Consumes: elementos DOM produzidos na Task 1; `sincronizarDetalhes()`, `atualizarVisibilidadeLeitosVazios()`, `salvarEstadoTudo()`, `preencherDataPadrao()`, `restaurarPreferenciaOcultarVazios()`, `restaurarEstadoLocal()` (já existentes em `site/index.html`).
- Produces: `checklistFonteTentarRetomarAutomatico(): Promise<void>`, usada pela IIFE final desta mesma task.

- [ ] **Step 1: Adicionar o bloco de vínculo com o Checklist**

Em `site/index.html`, logo depois da função `preencherDataPadrao` (por volta da linha 741) e **antes** da IIFE final `(() => { ... })();`, adicionar:

```js
  // --- Vínculo de leitura com o arquivo compartilhado do Checklist de Visita Multi (não escreve nele) ---

  const CHECKLIST_FONTE_DB_NAME = 'hemoam-isbar-checklist-fonte';
  const CHECKLIST_FONTE_STORE_NAME = 'handles';
  const CHECKLIST_FONTE_HANDLE_KEY = 'checklist-fonte-arquivo';
  const CHECKLIST_FONTE_SUPORTADO = 'showOpenFilePicker' in window;

  const CHECKLIST_PARA_ISBAR = {
    paciente: 'nome',
    dn: 'idadeDN',
    diagnosticos: 'diagnosticos',
    pendencias: 'pendencias',
    disp_cvc: 'disp_cvc',
    disp_tot: 'disp_tot',
    disp_svd: 'disp_svd',
    disp_sne: 'disp_sne',
    disp_sng: 'disp_sng',
    disp_shiley: 'disp_shiley',
    disp_tenkhoff: 'disp_tenkhoff',
    disp_outro: 'disp_outro',
    disp_outro_val: 'disp_outro_val',
  };

  let checklistFonteHandleAtual = null;
  let checklistFonteVinculado = false;
  let checklistFonteRetomadaEmAndamento = false;

  function checklistFonteAbrirDB() {
    return new Promise((resolve, reject) => {
      const req = indexedDB.open(CHECKLIST_FONTE_DB_NAME, 1);
      req.onupgradeneeded = () => {
        req.result.createObjectStore(CHECKLIST_FONTE_STORE_NAME);
      };
      req.onsuccess = () => resolve(req.result);
      req.onerror = () => reject(req.error);
    });
  }

  async function checklistFonteSalvarHandle(handle) {
    const db = await checklistFonteAbrirDB();
    return new Promise((resolve, reject) => {
      const tx = db.transaction(CHECKLIST_FONTE_STORE_NAME, 'readwrite');
      tx.objectStore(CHECKLIST_FONTE_STORE_NAME).put(handle, CHECKLIST_FONTE_HANDLE_KEY);
      tx.oncomplete = () => resolve();
      tx.onerror = () => reject(tx.error);
    });
  }

  async function checklistFonteCarregarHandle() {
    const db = await checklistFonteAbrirDB();
    return new Promise((resolve, reject) => {
      const tx = db.transaction(CHECKLIST_FONTE_STORE_NAME, 'readonly');
      const req = tx.objectStore(CHECKLIST_FONTE_STORE_NAME).get(CHECKLIST_FONTE_HANDLE_KEY);
      req.onsuccess = () => resolve(req.result || null);
      req.onerror = () => reject(req.error);
    });
  }

  async function checklistFonteRemoverHandle() {
    const db = await checklistFonteAbrirDB();
    return new Promise((resolve, reject) => {
      const tx = db.transaction(CHECKLIST_FONTE_STORE_NAME, 'readwrite');
      tx.objectStore(CHECKLIST_FONTE_STORE_NAME).delete(CHECKLIST_FONTE_HANDLE_KEY);
      tx.oncomplete = () => resolve();
      tx.onerror = () => reject(tx.error);
    });
  }

  function checklistFonteMostrarStatus(mensagem) {
    const el = document.getElementById('checklist-fonte-status');
    el.textContent = mensagem;
    el.style.display = mensagem ? '' : 'none';
  }

  function checklistFonteMostrarErro(mensagem) {
    const el = document.getElementById('checklist-fonte-erro');
    el.textContent = mensagem;
    el.style.display = mensagem ? '' : 'none';
  }

  function checklistFonteAtualizarBotoes({ mostrarVincular = false, mostrarRetomar = false, mostrarAcoes = false } = {}) {
    document.getElementById('checklist-fonte-vincular-btn').style.display = mostrarVincular ? '' : 'none';
    document.getElementById('checklist-fonte-retomar-btn').style.display = mostrarRetomar ? '' : 'none';
    document.getElementById('checklist-fonte-atualizar-btn').style.display = mostrarAcoes ? '' : 'none';
    document.getElementById('checklist-fonte-desvincular-btn').style.display = mostrarAcoes ? '' : 'none';
  }

  async function checklistFonteLerArquivo(handle) {
    const file = await handle.getFile();
    const texto = await file.text();
    if (!texto.trim()) return null;
    return JSON.parse(texto);
  }

  function checklistFonteAplicarDados(dadosChecklist) {
    if (!dadosChecklist || !dadosChecklist.beds) return;
    document.querySelectorAll('.bed-card[data-bed]').forEach(card => {
      const bed = card.dataset.bed;
      const origem = dadosChecklist.beds[bed];
      if (!origem) return;
      Object.entries(CHECKLIST_PARA_ISBAR).forEach(([campoChecklist, campoIsbar]) => {
        if (!(campoChecklist in origem)) return;
        const el = card.querySelector(`[data-field="${campoIsbar}"]`);
        if (!el) return;
        const valor = origem[campoChecklist];
        if (el.type === 'checkbox') el.checked = !!valor;
        else el.value = valor;
      });
    });
    sincronizarDetalhes();
    atualizarVisibilidadeLeitosVazios();
    salvarEstadoTudo();
  }

  async function checklistFonteAtualizarAgora() {
    if (!checklistFonteHandleAtual) return;
    try {
      const dados = await checklistFonteLerArquivo(checklistFonteHandleAtual);
      if (dados) checklistFonteAplicarDados(dados);
      checklistFonteMostrarErro('');
    } catch (e) {
      checklistFonteMostrarErro('Não foi possível ler o arquivo do Checklist — os dados sincronizados continuam os últimos lidos com sucesso.');
    }
  }

  document.getElementById('checklist-fonte-vincular-btn').addEventListener('click', async () => {
    let handles;
    try {
      handles = await window.showOpenFilePicker({
        types: [{ description: 'Dados do Checklist', accept: { 'application/json': ['.json'] } }]
      });
    } catch (e) {
      return; // usuário cancelou o seletor nativo
    }
    const handle = handles[0];
    checklistFonteHandleAtual = handle;
    checklistFonteVinculado = true;
    checklistFonteMostrarErro('');
    checklistFonteMostrarStatus(`Dados do Checklist vinculados (${handle.name})`);
    checklistFonteAtualizarBotoes({ mostrarAcoes: true });
    await checklistFonteAtualizarAgora();
    try {
      await checklistFonteSalvarHandle(handle);
    } catch (e) {
      console.warn('Não foi possível salvar a referência do arquivo do Checklist para retomada automática:', e);
    }
  });

  document.getElementById('checklist-fonte-atualizar-btn').addEventListener('click', () => {
    checklistFonteAtualizarAgora();
  });

  document.getElementById('checklist-fonte-desvincular-btn').addEventListener('click', () => {
    checklistFonteHandleAtual = null;
    checklistFonteVinculado = false;
    checklistFonteMostrarStatus('');
    checklistFonteMostrarErro('');
    checklistFonteRemoverHandle().catch(() => {});
    checklistFonteAtualizarBotoes({ mostrarVincular: true });
  });

  async function checklistFonteRetomarComPermissao() {
    if (checklistFonteRetomadaEmAndamento) return;
    const handle = checklistFonteHandleAtual;
    if (!handle || checklistFonteVinculado) return;
    checklistFonteRetomadaEmAndamento = true;
    try {
      let permissao;
      try {
        permissao = await handle.requestPermission({ mode: 'read' });
      } catch (e) {
        permissao = 'denied';
      }
      if (permissao !== 'granted') {
        checklistFonteAtualizarBotoes({ mostrarRetomar: true });
        return;
      }
      checklistFonteVinculado = true;
      checklistFonteMostrarStatus(`Dados do Checklist vinculados (${handle.name})`);
      checklistFonteAtualizarBotoes({ mostrarAcoes: true });
      await checklistFonteAtualizarAgora();
    } finally {
      checklistFonteRetomadaEmAndamento = false;
    }
  }

  function checklistFonteAgendarRetomadaViaGesto() {
    const tentar = () => {
      document.removeEventListener('pointerdown', tentar, true);
      document.removeEventListener('keydown', tentar, true);
      checklistFonteRetomarComPermissao();
    };
    document.addEventListener('pointerdown', tentar, true);
    document.addEventListener('keydown', tentar, true);
  }

  document.getElementById('checklist-fonte-retomar-btn').addEventListener('click', () => {
    checklistFonteRetomarComPermissao();
  });

  document.addEventListener('visibilitychange', () => {
    if (document.visibilityState === 'visible' && checklistFonteVinculado) {
      checklistFonteAtualizarAgora();
    }
  });

  async function checklistFonteTentarRetomarAutomatico() {
    if (!CHECKLIST_FONTE_SUPORTADO) return;
    let handle;
    try {
      handle = await checklistFonteCarregarHandle();
    } catch (e) {
      checklistFonteAtualizarBotoes({ mostrarVincular: true });
      return;
    }
    if (!handle) {
      checklistFonteAtualizarBotoes({ mostrarVincular: true });
      return;
    }

    let permissao;
    try {
      permissao = await handle.queryPermission({ mode: 'read' });
    } catch (e) {
      await checklistFonteRemoverHandle().catch(() => {});
      checklistFonteAtualizarBotoes({ mostrarVincular: true });
      return;
    }

    if (permissao === 'granted') {
      checklistFonteHandleAtual = handle;
      checklistFonteVinculado = true;
      checklistFonteMostrarStatus(`Dados do Checklist vinculados (${handle.name})`);
      checklistFonteAtualizarBotoes({ mostrarAcoes: true });
      await checklistFonteAtualizarAgora();
      return;
    }

    checklistFonteHandleAtual = handle;
    checklistFonteAtualizarBotoes({ mostrarRetomar: true });
    checklistFonteAgendarRetomadaViaGesto();
  }
```

- [ ] **Step 2: Ligar a retomada automática do vínculo à inicialização da página**

Logo em seguida (a IIFE final do arquivo), substituir:

```js
  (() => {
    restaurarPreferenciaOcultarVazios();
    restaurarEstadoLocal();
    if (preencherDataPadrao()) salvarEstadoTudo();
    atualizarVisibilidadeLeitosVazios();
  })();
```

por:

```js
  (async () => {
    restaurarPreferenciaOcultarVazios();
    restaurarEstadoLocal();
    await checklistFonteTentarRetomarAutomatico();
    if (preencherDataPadrao()) salvarEstadoTudo();
    atualizarVisibilidadeLeitosVazios();
  })();
```

- [ ] **Step 3: Verificar manualmente no navegador**

Pré-requisito: usar um navegador Chromium (Playwright com Chromium, ou Chrome) — a File System Access API não existe no Firefox/Safari.

Usando Playwright em `file:///Users/felipebarbosa/Desktop/Claude/Hemoam/site/checklist-visita-multi.html` e `file:///Users/felipebarbosa/Desktop/Claude/Hemoam/site/index.html`:

1. No Checklist, leito 415: preencher "Paciente:" com `Teste Vinculo`, "DN:" com `01/01/2020`, "Diagnósticos:" com `Diagnostico Teste`, marcar o checkbox "S" de um dispositivo (ex: CVC) e preencher "Pendências:" com `Pendencia Teste`. Clicar "Salvar dados (.json)" e guardar o caminho do arquivo baixado.
2. No ISBAR, clicar "Vincular arquivo do Checklist", selecionar o arquivo salvo no passo 1.
3. Confirmar que aparece o texto de status `Dados do Checklist vinculados (<nome do arquivo>)` e que os botões "Atualizar dados do Checklist"/"Desvincular Checklist" ficam visíveis (o botão "Vincular..." some).
4. Confirmar que, no leito 415 do ISBAR, os campos "Nome:", "Idade/DN:", "Diagnósticos:", "Pendências:" e o checkbox do dispositivo marcado foram preenchidos com os mesmos valores do Checklist.
5. Voltar ao Checklist, alterar "Diagnósticos:" para `Diagnostico Alterado`, clicar "Salvar dados (.json)" de novo (sobrescrevendo o mesmo arquivo, se o navegador perguntar).
6. No ISBAR, clicar "Atualizar dados do Checklist" → confirmar que "Diagnósticos:" do leito 415 passa a mostrar `Diagnostico Alterado`.
7. Clicar "Desvincular Checklist" → confirmar que o botão volta a ser "Vincular arquivo do Checklist" e que o status some.
8. Abrir o DevTools/console e conferir que não há erros durante todo o fluxo acima.

Expected: todos os itens acima conferem.

- [ ] **Step 4: Commit**

```bash
cd "/Users/felipebarbosa/Desktop/Claude/Hemoam/site"
git add index.html
git commit -m "Adiciona vínculo de leitura do Checklist de Visita Multi no ISBAR"
```

---

## Task 3: Verificação final ponta a ponta

**Files:**
- None (apenas verificação manual; nenhuma mudança de código esperada, a menos que a verificação encontre um problema — nesse caso, corrigir em `site/index.html` e commitar a correção antes de prosseguir).

- [ ] **Step 1: Rodar o checklist completo da spec (seção "Teste")**

Usando Playwright (Chromium) em `file:///Users/felipebarbosa/Desktop/Claude/Hemoam/site/index.html` e `file:///Users/felipebarbosa/Desktop/Claude/Hemoam/site/checklist-visita-multi.html`, numa única sessão:

1. Repetir o fluxo do Step 3 da Task 2 (vincular, atualizar, desvincular) em um leito diferente (ex: 416), confirmando os mesmos resultados.
2. Fechar a aba do ISBAR e abrir de novo (ou recarregar) **depois** de ter vinculado um arquivo (sem ter clicado "Desvincular") → confirmar que o vínculo é retomado automaticamente (status "Dados do Checklist vinculados (...)" aparece sem precisar escolher o arquivo de novo) ou que aparece o botão "Clique para atualizar dados do Checklist" caso o navegador exija um gesto do usuário para reconceder a permissão — clicar nesse botão e confirmar que o vínculo é retomado.
3. Vincular um arquivo `.json` inválido/corrompido (ex: `echo "não é json" > /tmp/invalido.json` e tentar vincular esse arquivo, ou editar manualmente um `.json` válido para quebrar a sintaxe e clicar "Atualizar dados do Checklist") → confirmar que aparece o aviso de erro no `#checklist-fonte-erro` e que os dados já preenchidos no ISBAR não são apagados.
4. Confirmar que o sentido já existente (ISBAR → Checklist, via "Vincular arquivo do ISBAR" no Checklist) continua funcionando sem alterações: preencher um leito no ISBAR, salvar, vincular esse arquivo no Checklist, confirmar que os campos aparecem lá.
5. Verificar a pré-visualização de impressão do ISBAR (`window.print()` / Ctrl+P): nenhum dos botões novos ("Vincular arquivo do Checklist" e afins, ou os spans de status/erro) deve aparecer — a `.toolbar` inteira já é ocultada via `@media print`.

Expected: todos os 5 itens conferem, sem erros no console do navegador.

- [ ] **Step 2: Registrar o resultado**

Se todos os itens do Step 1 passarem, nenhuma ação adicional é necessária — a feature está completa. Se algum item falhar, corrigir o código relevante em `site/index.html`, repetir o Step 1 a partir do item que falhou, e commitar a correção:

```bash
cd "/Users/felipebarbosa/Desktop/Claude/Hemoam/site"
git add index.html
git commit -m "Corrige <descrição específica do problema encontrado na verificação final>"
```
