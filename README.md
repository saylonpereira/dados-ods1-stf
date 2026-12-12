# dados-ods1-stf

Fichas de classificação por acórdão e banco de trechos do estudo sobre o ODS 1 (erradicação da pobreza) nas decisões do Supremo Tribunal Federal.

## Conteúdo

- **107 acórdãos/ações** do STF, período de 01/01/2016 a 03/11/2026.
- Cada trecho lido foi classificado em **N1, N2 ou N3** pela matriz do estudo. Totais: **5.587 trechos classificados** (N1: 24; N2: 2.641; N3: 2.922), **1.823 trechos sem menção** ao tema e **132 descartados**, somando **13.863 pontos** (N1 = 4, N2 = 3, N3 = 2).
- `fichas/`: uma ficha HTML por ação (`<CLASSE>_<NÚMERO>.html`, ex.: `ADI_3239.html`), na versão mais recente. Abre offline no navegador; os campos de resposta guardam o estado só no próprio navegador.
- `dados/trechos_ods1.csv`: o banco de trechos (UTF-8 com BOM, 1 linha por trecho lido, 7.542 linhas, ~22 MB).

## Colunas de `dados/trechos_ods1.csv`

| coluna | conteúdo |
|---|---|
| `id_unico` | identificador do trecho (ex.: `ADI 1568\|AC\|S2`) |
| `acao` | ação (classe e número) |
| `classe` | classe processual |
| `peca` | código da peça lida (AC, ED, MC, REF, RG, DM, QO etc., com sufixo numérico quando há mais de uma da mesma espécie) |
| `trecho_id` | número do trecho na peça |
| `paginas` | páginas do PDF cobertas pelo trecho |
| `nivel_final` | N1, N2, N3, `descartado` ou `sem_mencao` |
| `pontos` | pontos do nível (N1 4, N2 3, N3 2) |
| `motivo` | nota do leitor/revisão (classificados); motivo do descarte (descartados); vazio (sem menção) |
| `regra_id` | regra da revisão aplicada (vazio se nunca revisado) |
| `status` | origem do nível final (omissao, harness, revisao, recomendacao, regra_v50, bloco…, `descartado`, `sem_mencao`) |
| `texto_trecho` | texto do trecho lido |
| `contexto_anterior` | contexto não classificado que antecede o trecho |
| `ficha_html` | caminho da ficha da ação, relativo à raiz deste repositório |

## Data

Banco gerado em 05/12/2026.

## Método

O manual de escolhas metodológicas está no repositório do estudo: [link a ser inserido].
