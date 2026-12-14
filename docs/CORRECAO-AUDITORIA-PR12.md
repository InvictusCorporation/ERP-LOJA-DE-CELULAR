# Correção da auditoria do PR #12

A verificação do GitHub Actions interrompia a integração no comando
`pnpm audit --prod --audit-level high`, antes dos testes, por causa do
override de `effect` em 3.20.0, dependência transitiva do Prisma.

O override e o lockfile foram atualizados para 3.22.1, versão corrigida
indicada em https://github.com/advisories/GHSA-7589-6fvf-x4pw.
Não foram desativadas verificações nem ignorados alertas.

A auditoria após a atualização terminou com código zero: nenhum alerta
alto ou crítico; permanecem sete alertas moderados. O fluxo do PR executa
novamente TypeScript, testes de API, testes de navegador e build.

Ao integrar uma entrega, conferir os checks do SHA atual no GitHub mesmo
quando a validação local anterior passou: os avisos de dependências podem
ter mudado. Alterações fiscais locais ainda não commitadas não fazem parte
desta correção nem do PR #12.
