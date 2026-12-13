# AGENTS.md — portfolio

Regras para agentes de IA e colaboradores neste repositório. Idioma de trabalho: pt-BR.

## Objetivo
Portfólio público do Coutinho: vitrine de projetos demonstrativos de sites e landing pages. Deve continuar público para qualquer pessoa ver. Não é site de captação de leads e não tem integrações ativas de cliente.

## Estrutura
- `index.html` — página principal do portfólio.
- Pastas de projetos (ex.: `aurelia-clinic`, `bside`, `fitprime`, `lojavirtual`) — cada uma é um projeto demonstrativo independente.
- `.github/workflows/security.yml` — Gitleaks (secret scanning) somente leitura.
- `.github/dependabot.yml` — atualização semanal das GitHub Actions.
- `SECURITY.md` — como reportar vulnerabilidades.
- HTML/CSS/JS estático, sem build. Não introduzir framework ou build sem aprovação.

## Convenções
- Commits em Conventional Commits (ex.: `docs:`, `ci(security):`, `feat:`).
- Textos visíveis em pt-BR, claros e sem promessas exageradas.
- Mudanças pequenas e revisáveis; salvar incrementalmente.
- Não apagar nem renomear projetos existentes sem aprovação.

## Segurança (inegociável)
- Nunca commitar `.env`, chave, token, senha ou qualquer segredo — nem em código, nem em README, nem em issue/PR. Segredo vai para variáveis de ambiente / GitHub Secrets.
- Não expor dado de cliente: nome, contato, métrica, identificador interno ou detalhe de integração só entra se for público e autorizado.
- Se encontrar segredo exposto, não copie o valor: reporte apenas arquivo e tipo, e avise o Coutinho para rotacionar.
- Manter `.gitignore`, Gitleaks, secret scanning e push protection ativos.

## Aprovação prévia do Coutinho
Pedir aprovação antes de: publicar/deployar, apagar qualquer coisa, mudar visibilidade do repositório, enviar mensagem a terceiros, gastar dinheiro ou alterar site de cliente no ar.

## Regras de tráfego e mensuração (quando aplicável)
- Decisão com janela de 7 dias: não julgar campanha/conjunto por um dia isolado; avaliar o período de 7 dias.
- Respeitar o teto de orçamento por cliente definido pelo Coutinho; nunca ultrapassar sem aprovação.
- Nunca pausar campanha/conjunto com ROAS positivo sem aprovação explícita.
- `Contact` é diferente de `Lead`: contato iniciado não é lead qualificado; não misturar os eventos nem as métricas.
- Todo evento de conversão deve ter `event_id` único (deduplicação entre navegador e servidor); nunca reutilizar `event_id`.
