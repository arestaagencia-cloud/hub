# Hub ArestAgência

Painel administrativo da ArestAgência em https://hub.arestagencia.com.br (GitHub Pages, branch `main`, raiz).

Áreas em subpáginas: / Operação (no ar), /financeiro/, /administrativo/, /projetos/ (em breve). Quem vê cada área é decidido pela função `acesso` do Supabase arestagencia-gestao (código no repositório `administrativo`).

- `/` página inicial (cards das áreas) e `/financeiro/`, `/administrativo/`, `/projetos/`: `gerar_admin.py` (repo `entregas`)
- `/operacao/`: HUB de entregas (upload, painéis dos clientes, calendário): `gerar_hub.py --pagina ../hub`.
  Os dados vêm cifrados de https://entregas.arestagencia.com.br/hub-dados.json, publicados de hora em hora pelo robô.
- `/operacao/bailes/`: painel interno dos bailes: `gerar_bailes.py --hub ../hub`

Regra: entregas.arestagencia.com.br = o que o cliente vê; hub.arestagencia.com.br = tudo que é interno da equipe.
Login Google: entra quem abre a "Chave do Hub" no Drive; o mesmo login vale para todas as páginas do Hub.

Nunca colocar dados financeiros, de clientes ou da equipe neste repositório: ele é público.
Esses dados vêm do Supabase, por funções que conferem o login Google.
