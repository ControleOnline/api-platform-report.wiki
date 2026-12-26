# Catálogo único do dashboard (Home do Gestor ↔ widget Android)

Origem: ControleOnline/app-community#2253.

## Regra
Todo indicador da Home do Gestor nasce **uma vez**, em `src/Service/ReportDashboardCatalog.php`. A Home do app e o widget Android leem a mesma lista; não existe lista de cards no app nem no widget.

## Endpoints
- `GET /report/dashboard/cards` — cards ativos, na ordem do painel. `?widget=1` traz só os que cabem no widget.
- `GET /report/dashboard/summary?companyId=1&period=today|week|all&cards=a,b&timezone=America/Sao_Paulo` — valores em lote (até 8). Cada item traz `status` (`ok`, `error`, `unavailable`), `value`, `format`, `period` e `updatedAt`; `summary` traz `catalogVersion`.

## Campos de um card
`id` estável · `title` + `titleKey` (tradução) · `description` + `descriptionKey` · `format` (`money`, `integer`, `percent`, `text`) · `icon` · `periods` (vazio = total atual) · `permission` (rota do menu exigida) · `route` (tela aberta no toque) · `widgetSizes` (`2x1`, `4x2`; vazio = só no painel) · `active` · `source` (só no servidor).

## Como criar um card novo
1. Acrescente o card no catálogo com `source` apontando para uma coleção/summary que já existe no módulo dono do dado (`aggregate: count` ou `summary` + `path`). Não recalcule regra de negócio no report.
2. Rode os testes do módulo (workflow *Module checks*).
3. Publicado na API, o card aparece na Home e como opção do widget **sem release do app**. Só precisa de release se pedir um visual novo no widget.
4. Para tirar um card, use `active: false`: some das opções; widget que já o tinha mostra "indisponível · reconfigure".

## Segurança
`ROLE_HUMAN`. Contagens passam pelas extensões de coleção do ApiPlatform (filtros e segurança do domínio, como `OrderSecurityExtension`); o app ainda esconde cards cuja `permission` não está no menu do usuário.
