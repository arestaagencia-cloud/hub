# Hub ArestAgência

Painel administrativo da ArestAgência em https://hub.arestagencia.com.br (GitHub Pages, branch `main`, raiz).

Abas: Operação (no ar), Financeiro, Administrativo e Projetos (em breve).

O `index.html` é gerado no repositório `entregas` por `python3 gerar_admin.py --saida <este repo>/index.html`
(template `admin_template.html`). Login Google: entra quem abre a "Chave do Hub" no Drive.

Nunca colocar dados financeiros, de clientes ou da equipe neste repositório: ele é público.
Esses dados vêm do Supabase, por funções que conferem o login Google.
