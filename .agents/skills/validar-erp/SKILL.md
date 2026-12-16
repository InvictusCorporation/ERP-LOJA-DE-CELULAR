---
name: validar-erp
description: Validar alterações do ERP Invictus antes de publicar ou ao solicitar testes de regressão.
---
Leia AGENTS.md, os guias locais e o diff. Liste módulos afetados e critérios de aceite.
Trabalhe em cópia isolada com dados fictícios, sem credenciais reais, serviços externos ou acesso a produção. Instale dependências conforme o arquivo de bloqueio do projeto.
pnpm test
Se houver test:e2e, confira o servidor local e o banco descartável antes de executar o script pelo gerenciador do projeto. Simule integrações externas.
Confira permissões e separação por empresa e filial. Para vendas, confira estoque e caixa antes e depois de cancelar. Para agenda, teste conflito de horário.
Informe comandos, resultados, falhas reproduzíveis e cenários não executados. Não considere aprovado um teste ausente ou bloqueado. Não publique nem faça deploy.
