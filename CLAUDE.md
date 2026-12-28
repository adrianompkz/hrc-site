# hrc-site — Visualizador HRC e Pre-Flop Trainer (GitHub Pages)

Site público em https://adrianompkz.github.io/hrc-site/ (publica sozinho a cada `git push` na `main`).
O site é aberto (só para amigos); nada aqui é segredo. A "fábrica" (scripts Python que leem o .hrcv)
fica no repositório PRIVADO `adrianompkz/hrc-scripts`, clonado ao lado: `../hrc-scripts`.
**Nunca copiar scripts Python para este repositório.**

Responder sempre em português.

## Estrutura
- `index.html` — redireciona para `trainer/`.
- `trainer/` — Pre-Flop Trainer: `index.html` (página inteira), `index.json` (lista de mãos/spots) e um slim por mão.
- `viz/` — Visualizador HRC 2: `index.html` (sem `#slug` mostra a lista de mãos; `#<slug>` abre `<slug>.txt`),
  `index.json` ([{slug, name}], gerado dos .txt) e uma árvore `.txt` por mão (gzip+base64, fmt=2).
- `trainer-drii/` — Trainer pessoal do usuário (dr.drii), separado do Veg Pool: `index.html` só carrega o `../trainer/index.html` (mudança no site vale para os dois; troca título, chave do localStorage e rótulo do link),
  com `index.json` e slims próprios. Mãos dele NUNCA vão para `trainer/`; as árvores ficam no mesmo `viz/`, com nome "dr.drii - …".
  Modo Geral dele: `trainer-drii/geral.json` e `trainer-drii/geral/` (funções `mao()` e `gravar()` do geral.py, com a pasta trocada).
- `viz-ctb/` — Visualizador só das mãos do CTB (pedido do usuário, 28/12/2026): `index.html` só carrega o `../viz/index.html`; `index.json` e árvores `.txt` próprios. Mãos do CTB NUNCA vão para `viz/` nem `trainer/`.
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
- Modo Geral: `geral.json` = {slug do viz: [{p (quem decide), t, spec, cat}]} e `geral/<slug>.txt` (slim com esses spots). Gerados por
  `../hrc-scripts/geral.py`; o `fase3_viz.py` já grava os dois quando a saída é `trainer/`. **Incluir no commit da mão nova.**
  Sem eles, a mão aparece no Geral só com os spots do `index.json`. Se a árvore em `viz/` ou os spots do `index.json` mudarem: `python -I ../hrc-scripts/geral.py . <slug>` (sem slug = todas).
- Slims antigos `.json` (12 mãos do Visualizador antigo) continuam funcionando.

## Mão nova no Trainer
1. .hrcv do usuário em `C:\Users\adria\OneDrive\Desktop\hrcv`.
2. `python ../hrc-scripts/fase3.py "<mão>.hrcv" <slug> "<spec>" <hero> <saida>` → `<saida>/v2/<slug>.txt` (Visualizador 2)
   e `<saida>/tr/<slug>.txt` (slim do Trainer); imprime JSON com line e spots.
   Spec termina ANTES da última ação do hero. Linha real = descrição + títulos dos spots da página do Notion (Mãos VegPool).
   Sem o .hrcv (árvore já em `viz/`): `python ../hrc-scripts/fase3_viz.py viz/<slug>.txt <slug> "<spec>" <hero> trainer/<slug>.txt` (mesmo resultado).
   Título sempre "Torneio - mão" (o filtro Torneio agrupa por ele), mesmo quando a página do Notion usa número + spot.
3. Copiar o slim para `trainer/`, acrescentar a entrada no `trainer/index.json`, commit e push.
- Slug = nome do .hrcv em minúsculas; `$`, `%`, `+` removidos; `₮` vira `t`; o resto que não for letra/número vira hífen, sem repetir.

## Regras do Trainer (não mudar sem pedido do usuário)
- Correção: Correto = HRC joga a ação ≥10% E perda ≤0,05% TE; Impreciso = ≥1% ou perda ≤0,02% TE; Erro = resto.
- Mão do Hero só sorteia mão conhecida e jogada pelo próprio hero: ficam fora `hh` "-", player "Outro" e entradas com `"alheia":1` (mão de outro jogador, ex. mãos de stream do Gtavares). Nos outros sorteios entram normalmente.
- Modos de jogo (24/12/2026): **Spot do Hero** (padrão) = só os spots da dúvida (`main`), com os 4 sorteios; **Geral** = todos os spots
  rodados diretamente, do hero e dos vilões (quem decide senta no lugar do hero), sem o sorteio Mão do Hero.
- Sorteios: Mão do Hero (padrão), VPIP + Close to Bottom, Close to Bottom, Aleatória do range. Close to Bottom = até 2 casas de kicker de cada lado da borda; 1 casa se o VPIP do spot (não-fold do range que chega) for < 30%. Só no sorteio Close to Bottom: corta as mãos com EV de jogar > 0,05% TE acima do fold (se todas passam, ficam as 3 menores). Se só AA joga: apenas AKs, AKo, KK e QQ.
- Detalhes completos (layout, PKO, Avg Stack, reações dos vilões): doc `claude/trainer-preflop.md` do projeto "HH de mãos" no claude.ai.

## Pendências (16/12/2026)
1. **Hey JTs (`trainer/jts.json`) não migrou** (4,9 MB, acima do limite de download do claude.ai). O .hrcv
   "Hey - $5,250 Sunday Bounty Hunters Super HR - JTs - PKO 50%+ left" NÃO está na pasta hrcv (16/12): pedir ao usuário.
   Com ele: fase3.py com hero CO e spec "MP R,HJ C,CO R8,SB A,HJ A", trocar `file` da entrada "hey-jts" e apagar o jts.json.
2. ~~Migrar o Visualizador HRC 2~~ feito em 16/12 (260 árvores = 249 do Visualizador 2 + 11 do antigo, ~340 MB). Ressalva: as 109 mãos sem entrada no Trainer usam a
   linha até o open deduzida pelas amostras (inferline.py), sem marcar como "não rodado" quem foldou depois do open.
   13 árvores sem .hrcv local (Hey/Selouan 100K SHR, GabRonchi, Gtavares WSOP Paradise) foram copiadas do artefato.
3. ~~Trocar os links `viz` do Trainer e "Árvore Completa" do Notion~~ feito em 16/12: 138 links do trainer/index.json e
   138 páginas da Mãos VegPool apontam para `https://adrianompkz.github.io/hrc-site/viz/#<slug>`. Ficaram no claude.ai:
   Hey JTs (`#jts`, depende da pendência 1), a mão 99 do Visualizador antigo (`Vmr3…#99`, 4,7 MB, não deu para baixar) e Padilha JTs
   (artefato G6MUUTYneWgwiSVTyRB3n7, outro visualizador).

## Visualizador — mão nova ou regerar
- `python ../hrc-scripts/viz_all.py "C:\Users\adria\OneDrive\Desktop\hrcv" trainer/index.json <saida> 8` gera `<saida>/<slug>.txt`
  para todo .hrcv que ainda não tem .txt em <saida> (mão do Trainer: fase3 com a spec; outras: linha deduzida). Log em `<saida>/_log.json`.
- Copiar os .txt para `viz/` e regerar `viz/index.json` (slug + campo name de cada .txt).

## Git
- Commits pequenos, mensagem em português dizendo o que mudou. Conferir no navegador depois do push (o Pages leva ~1 min).
