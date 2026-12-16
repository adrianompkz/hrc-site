# hrc-site — Visualizador HRC e Pre-Flop Trainer (GitHub Pages)

Site público em https://adrianompkz.github.io/hrc-site/ (publica sozinho a cada `git push` na `main`).
O site é aberto (só para amigos); nada aqui é segredo. A "fábrica" (scripts Python que leem o .hrcv)
fica no repositório PRIVADO `adrianompkz/hrc-scripts`, clonado ao lado: `../hrc-scripts`.
**Nunca copiar scripts Python para este repositório.**

Responder sempre em português.

## Estrutura
- `index.html` — redireciona para `trainer/`.
- `trainer/` — Pre-Flop Trainer: `index.html` (página inteira), `index.json` (lista de mãos/spots) e um slim por mão.
- `viz/` — (a criar) Visualizador HRC 2.
- `.nojekyll` — não apagar (sem ele o GitHub Pages ignora alguns arquivos).

## Limites
- Arquivo ≤ 100 MB (limite do Git); site inteiro ≤ 1 GB. Os .hrcv brutos NUNCA entram aqui.

## Trainer — formatos
- `index.json`: lista; cada mão = id, file, hero (posição com nome da árvore), player, hh (mão real; "-" = sorteia),
  title ("Torneio - mão"), mom (Momento do Notion), itm (opcional), notion (URL da página), viz (link Árvore Completa),
  spots [{t, spec, cat}], main (índices dos spots principais; padrão = último spot da linha real).
- spec = ações não-fold antes da decisão do hero, na ordem da linha real, ex. "CO R2.2,BU R5"
  (R<bb>; R sem valor = 1º size; A = maior raise/all-in; C = call; X = check). Quem não aparece dá fold.
- cat: RFI, vs Open, vs 3bet, vs 4bet, vs 5bet, vs Raise-Call, vs Squeeze, vs Limp, vs Iso.
- Slim novo `<slug>.txt` = gzip+base64 do JSON fmt=2 (estratégia 0..1000, EV em 0,001% TE). c=-2 = nó não rodado; c=-1 = podado.
- Slims antigos `.json` (12 mãos do Visualizador antigo) continuam funcionando.

## Mão nova no Trainer
1. .hrcv do usuário em `C:\Users\adria\OneDrive\Desktop\hrcv`.
2. `python ../hrc-scripts/fase3.py "<mão>.hrcv" <slug> "<spec>" <hero> <saida>` → `<saida>/v2/<slug>.txt` (Visualizador 2)
   e `<saida>/tr/<slug>.txt` (slim do Trainer); imprime JSON com line e spots.
   Spec termina ANTES da última ação do hero. Linha real = descrição + títulos dos spots da página do Notion (Mãos VegPool).
3. Copiar o slim para `trainer/`, acrescentar a entrada no `trainer/index.json`, commit e push.
- Slug = nome do .hrcv em minúsculas; `$`, `%`, `+` removidos; `₮` vira `t`; o resto que não for letra/número vira hífen, sem repetir.

## Regras do Trainer (não mudar sem pedido do usuário)
- Correção: Correto = HRC joga a ação ≥10% E perda ≤0,05% TE; Impreciso = ≥1% ou perda ≤0,02% TE; Erro = resto.
- Sorteios: Mão do Hero (padrão), VPIP + Close to Bottom, Close to Bottom, Aleatória do range.
- Detalhes completos (layout, PKO, Avg Stack, reações dos vilões): doc `claude/trainer-preflop.md` do projeto "HH de mãos" no claude.ai.

## Pendências (16/12/2026)
1. **Hey JTs (`trainer/jts.json`) não migrou** (4,9 MB, acima do limite de download do claude.ai). Regerar com fase3.py a partir do .hrcv
   (Hey - ... JTs) em formato .txt, trocar `file` da entrada id "hey-jts" no index.json e apagar a referência ao jts.json.
2. **Migrar o Visualizador HRC 2** para `viz/`: regerar os .txt (extract_rodado.py / fase3.py, poda nova) a partir dos .hrcv locais
   em vez de baixar do claude.ai (~250 MB). Página-base: `../hrc-scripts` (render.html / visualizador) ou pedir o index.html ao usuário.
   Pode recolocar as árvores que tinham sido tiradas por falta de espaço.
3. Depois do Visualizador: trocar os links `viz` do `trainer/index.json` (hoje apontam para o claude.ai) e os links
   "Árvore Completa" das páginas da Mãos VegPool no Notion para `https://adrianompkz.github.io/hrc-site/viz/#<slug>`.

## Git
- Commits pequenos, mensagem em português dizendo o que mudou. Conferir no navegador depois do push (o Pages leva ~1 min).
