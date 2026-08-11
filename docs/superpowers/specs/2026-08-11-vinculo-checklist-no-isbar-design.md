# Vínculo do Checklist de Visita Multi no ISBAR

## Contexto

O `site` tem dois formulários independentes, sem backend, cada um com seu
próprio autosave em `localStorage` e botões "Salvar dados (.json)" /
"Carregar dados (.json)":

- `index.html` — ISBAR (passagem de plantão).
- `checklist-visita-multi.html` — Checklist de Visita Multiprofissional.

Desde `e9b2cd2` (Checklist) existe um vínculo de leitura em **um sentido só**:
o Checklist tem um botão "Vincular arquivo do ISBAR" que usa a File System
Access API (`showOpenFilePicker`) para apontar para o `.json` que o ISBAR
salva, relê esse arquivo (manualmente ou ao voltar para a aba) e aplica os
campos em comum (nome, idade/DN, diagnósticos, dispositivos) nos cards de
leito correspondentes do Checklist. O ISBAR não tem o equivalente: se a
equipe preenche o Checklist primeiro, precisa redigitar os mesmos dados no
ISBAR na sequência.

Ambos os arquivos já compartilham a mesma convenção de marcação
(`data-bed`/`data-field` por leito) e as mesmas funções de estado
(`coletarEstado`, `restaurarEstado`, `salvarEstadoTudo`, `sincronizarDetalhes`,
`atualizarVisibilidadeLeitosVazios`), então o mecanismo de vínculo já
validado no Checklist pode ser replicado no ISBAR sem inventar uma
abordagem nova.

## Objetivo

Permitir que, preenchendo primeiro o Checklist de Visita Multi, os dados em
comum apareçam automaticamente no ISBAR (mesmo leito) sem redigitação —
espelhando, na direção contrária, o vínculo que já existe hoje
(ISBAR → Checklist).

## Não-objetivos

- Escrita: o ISBAR nunca escreve no arquivo `.json` do Checklist (só lê),
  do mesmo jeito que o Checklist nunca escreve no arquivo do ISBAR hoje.
- Sincronização em tempo real/rede — continua sendo leitura sob demanda de
  um arquivo local escolhido pelo usuário (sem servidor).
- Mudar o mecanismo existente ISBAR → Checklist (permanece como está).
- Sincronizar os campos de detalhe de inserção de dispositivo
  (`disp_*_insercao` no Checklist / `disp_*_val` no ISBAR) — cada um tem
  semântica própria por formulário, igual já é tratado hoje no sentido
  oposto.

## Mecanismo — Vínculo de leitura Checklist → ISBAR

Réplica, em `index.html`, do bloco `isbarFonte*` já existente em
`checklist-visita-multi.html`, com nomes trocados (`checklistFonte*`) e
mapeamento de campos invertido.

**Botões novos na toolbar do ISBAR** (mesmo estilo/comportamento dos já
existentes no Checklist, ocultos por padrão e alternados conforme o
estado do vínculo):
- `checklist-fonte-vincular-btn` — "Vincular arquivo do Checklist"
- `checklist-fonte-retomar-btn` — "Clique para atualizar dados do Checklist"
- `checklist-fonte-atualizar-btn` — "Atualizar dados do Checklist"
- `checklist-fonte-desvincular-btn` — "Desvincular Checklist"
- `checklist-fonte-status` / `checklist-fonte-erro` — spans de status/erro

**Mapeamento de campos** — `CHECKLIST_PARA_ISBAR` (inverso do
`ISBAR_PARA_CHECKLIST` atual, mais `pendencias`):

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

**Fluxo, idêntico ao existente no Checklist (só invertendo a origem):**
1. Usuário clica "Vincular arquivo do Checklist" → `showOpenFilePicker`
   filtrando `.json` → guarda o `FileSystemFileHandle` em memória e num
   IndexedDB próprio (`hemoam-isbar-checklist-fonte`, store `handles`,
   chave `checklist-fonte-arquivo`) para retomar em sessões futuras.
2. Lê o arquivo (`handle.getFile()` → `file.text()` → `JSON.parse`), aplica
   os campos mapeados por leito (`data-bed` casando com `data-bed`) usando
   `CHECKLIST_PARA_ISBAR`, e então chama as funções de estado já existentes
   do ISBAR: `sincronizarDetalhes()`, `atualizarVisibilidadeLeitosVazios()`,
   `salvarEstadoTudo()`.
3. Botão "Atualizar dados do Checklist" relê o mesmo arquivo sob demanda;
   também relê automaticamente quando a aba volta a ficar visível
   (`visibilitychange`), se o vínculo segue ativo.
4. Ao recarregar a página, tenta retomar o handle salvo no IndexedDB; se o
   navegador exige um gesto do usuário para reconceder permissão, mostra o
   botão "Clique para atualizar dados do Checklist" em vez de tentar
   silenciosamente.
5. "Desvincular Checklist" limpa o handle em memória e no IndexedDB e volta
   a mostrar o botão "Vincular arquivo do Checklist".

**Compatibilidade:** a File System Access API só existe em navegadores
Chromium. Os botões novos só aparecem (`ISBAR_FONTE_SUPORTADO` →
`CHECKLIST_FONTE_SUPORTADO`, checando `'showOpenFilePicker' in window`)
quando suportado — mesmo comportamento já existente no Checklist.

## Tratamento de erros

- Arquivo `.json` ilegível/corrompido ao atualizar → mostra aviso de erro
  no span `checklist-fonte-erro`, mantém os últimos dados sincronizados com
  sucesso (não apaga o que já estava preenchido).
- Permissão de leitura do arquivo revogada pelo navegador → botão de
  retomar por gesto, sem falhar silenciosamente.
- Usuário cancela o seletor de arquivo → nenhuma mudança de estado.

## Teste

Validar manualmente no navegador (Chromium, via `file://.../site/index.html`
e `file://.../site/checklist-visita-multi.html`):
1. Preencher nome, DN, diagnóstico, um dispositivo e pendências de um leito
   no Checklist; salvar dados (.json).
2. No ISBAR, clicar "Vincular arquivo do Checklist" e escolher o arquivo
   salvo → os mesmos campos aparecem no leito correspondente do ISBAR.
3. Alterar o diagnóstico no Checklist, salvar de novo (mesmo nome de
   arquivo/sobrescrever) e clicar "Atualizar dados do Checklist" no ISBAR →
   o novo valor aparece.
4. Fechar e reabrir o ISBAR → vínculo é retomado automaticamente (ou pede
   um clique, dependendo da permissão do navegador), sem precisar escolher
   o arquivo de novo.
5. Clicar "Desvincular Checklist" → botão volta a "Vincular arquivo do
   Checklist", novas atualizações do Checklist deixam de refletir no ISBAR.
6. Tentar vincular um arquivo `.json` inválido/corrompido → aviso de erro,
   dados atuais do ISBAR preservados.
7. Confirmar que o sentido já existente (ISBAR → Checklist) continua
   funcionando sem alterações.
