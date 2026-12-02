# Hub ArestAgência

Painel administrativo da ArestAgência em https://hub.arestagencia.com.br (GitHub Pages, branch `main`, raiz).

Áreas em subpáginas: / Operação (no ar), /financeiro/, /administrativo/, /projetos/ (em breve). Quem vê cada área é decidido pela função `acesso` do Supabase arestagencia-gestao (código no repositório `administrativo`).

O `index.html` é gerado no repositório `entregas` por `python3 gerar_admin.py --raiz <este repo> --base /`
(template `admin_template.html`). Login Google: entra quem abre a "Chave do Hub" no Drive.

Nunca colocar dados financeiros, de clientes ou da equipe neste repositório: ele é público.
Esses dados vêm do Supabase, por funções que conferem o login Google.
