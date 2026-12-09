# Desenvolvimento com múltiplos agentes

Este protocolo organiza o trabalho sobre a arquitetura existente do Meqyro. O
agente principal coordena a execução e responde pelo resultado integrado. Use
paralelismo quando houver tarefas independentes com critérios de aceitação claros.

## Estrutura e entrada

| Local                                                      | Finalidade                                                            |
| ---------------------------------------------------------- | --------------------------------------------------------------------- |
| [`../../AGENTS.md`](../../AGENTS.md)                       | Regras comuns, lidas por todos os agentes                             |
| `.codex/config.toml`                                       | Limite de até três subagentes simultâneos                             |
| `.codex/agents/*.toml`                                     | Papéis especializados descobertos pelo Codex                          |
| [`templates/agent-task.md`](templates/agent-task.md)       | Contrato de delegação e escopo de edição                              |
| [`templates/agent-handoff.md`](templates/agent-handoff.md) | Evidências e entrega ao coordenador                                   |
| [`tasks/README.md`](tasks/README.md)                       | Registro de tarefas e responsáveis                                    |
| `.agents/tasks/`                                           | Auditorias históricas existentes; consultar com verificação no código |

Os arquivos TOML seguem o formato oficial de
[agentes personalizados do Codex](https://learn.chatgpt.com/docs/agent-configuration/subagents#custom-agents).
Cada papel define nome, descrição e instruções. Modelo e esforço de raciocínio são
herdados do agente principal. O limite de três subagentes deixa a coordenação no
chat principal; limites menores do cliente ou da organização prevalecem.

A configuração local é carregada em projetos confiáveis. Abra uma nova sessão no
projeto para verificar a descoberta dos papéis; a criação dos arquivos não prova que
um cliente já aberto os recarregou. Consulte
[configuração por projeto](https://learn.chatgpt.com/docs/config-file/config-basic).
Em clientes sem suporte a esses papéis, o coordenador pode usar suas instruções em
prompts de delegação. Não habilite permissões adicionais para carregar a configuração.

## Papéis

| Papel Codex       | Responsabilidade                                             | Escopo típico, sujeito à tarefa                              |
| ----------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `meqyro_explorer` | Localizar fluxo real, contratos, testes e riscos; sem editar | Leitura dos módulos relacionados                             |
| `meqyro_frontend` | Páginas, componentes, acessibilidade e estados da interface  | `src/components/`, páginas em `src/app/`, estilos            |
| `meqyro_backend`  | Serviços, APIs, pagamentos, consentimento e relatórios       | `src/features/`, `src/app/api/`, testes relacionados         |
| `meqyro_domain`   | Conteúdo, scoring e compatibilidade das versões dos quizzes  | `src/content/`, `src/features/scoring/`, testes relacionados |
| `meqyro_database` | Propor migrações, revisar RLS, persistência e Edge Functions | Novas migrações, funções e testes relacionados               |
| `meqyro_reviewer` | Revisar correção, segurança e evidências; sem editar         | Diff e caminhos afetados; verificações locais combinadas     |

O coordenador permanece no chat principal. Ele define prioridades, resolve
dependências, atribui caminhos, revisa entregas e faz a integração. Os caminhos
típicos acima não são reservas permanentes: só o contrato de cada tarefa autoriza
edições. Backend e domínio, por exemplo, não podem editar scoring simultaneamente.

## Preparar e distribuir

1. Leia `AGENTS.md` e os documentos exigidos para a área. Consulte o código antes de
   propor mudanças. Registre `git status --short --branch` e `git rev-parse HEAD`.
2. O coordenador sincroniza a branch de trabalho com `git pull --ff-only` quando a
   árvore permitir. Se houver alterações, preserve-as e escolha uma integração
   segura; não faça stash ou reset indiscriminado. Não mude a branch base por suposição.
3. Crie uma ficha por tarefa com o [modelo](templates/agent-task.md), em
   `docs/ai/tasks/<id>.md`. Só o coordenador atualiza o registro central. Inclua uma
   referência ao pedido do usuário e repasse as restrições relevantes ao subagente.
4. Defina o objetivo observável, os arquivos que podem mudar, os que são apenas
   leitura, os contratos usados e os critérios de aceitação. Registre quem edita cada
   arquivo compartilhado antes de liberar duas tarefas dependentes.
5. Delegue somente tarefas prontas. Informe o diretório de trabalho, SHA base, papel,
   ficha da tarefa e formato de entrega. O agente deve confirmar o escopo e avisar o
   coordenador se precisar de outros arquivos.
6. Receba o resumo e revise o diff antes de integrar. Falhas, cancelamentos e tarefas
   sem evidência ficam explícitos no registro; liberar um arquivo exige encerrar ou
   interromper o escritor anterior primeiro.

Uma alteração em contrato vem antes dos consumidores. Para uma entrega com API e
interface, por exemplo, o backend define o contrato, o frontend implementa o
consumidor depois da confirmação e o revisor avalia o resultado integrado. Enquanto
isso, exploração e revisão de testes existentes podem ocorrer em paralelo.

## Escolher o isolamento

### Subagentes no mesmo checkout

Todos veem os mesmos arquivos e o mesmo índice Git. Atribua arquivos distintos e
mantenha um único escritor por arquivo, inclusive testes e documentação. Um agente
que precise de um arquivo ocupado descreve a mudança ao coordenador e aguarda a
realocação; não edita por conta própria.

Somente o coordenador executa `git pull`, mudanças de branch, stash, stage, commit,
merge, cherry-pick, instalações e geração de seed. Agentes entregam o diff sem
commit. Evite `git add .`, `git reset --hard`, `git clean` e formatação de todo o
repositório durante trabalho paralelo. Formate apenas os arquivos atribuídos.

Serialize comandos que escrevem estado compartilhado: `next dev`, `pnpm build`,
`pnpm typecheck` (usa cache incremental), Vitest no mesmo cache, geração de conteúdo
e ciclo de vida do Supabase. Combine a execução de testes com o coordenador. Uma
checagem pode observar arquivos incompletos de outro agente: valide novamente sobre
o diff integrado quando necessário.

### Agentes em worktrees separados

Prefira este modo para implementações maiores ou que exigem builds independentes.
Use uma branch `codex/<tarefa>` por worktree, baseada no SHA escolhido pelo
coordenador. No ambiente desktop atual, crie-os sob
`C:\Users\ingev\.codex\worktrees\<tarefa>\meqyro` com `git worktree add` e vincule
o checkout ao chat com a ferramenta de anexos do Codex, quando disponível. Não
crie outro chat do usuário sem pedido explícito.

Cada agente pode fazer commits seletivos no próprio worktree quando isso estiver
previsto na ficha. O coordenador integra os commits de forma sequencial na branch
de integração e resolve conflitos com os responsáveis. Worktrees compartilham o
repositório Git: não remova ou limpe um worktree ocupado, nem faça operações
concorrentes sobre a mesma branch.

Configure dependências, porta HTTP e ambiente local em cada checkout. Nunca copie
credenciais de Production para viabilizar um agente. Worktrees não isolam portas,
Docker, banco hospedado, dados de teste, aliases Vercel ou destinos de webhook.
Resets e testes que alteram dados exigem banco local descartável reservado à tarefa;
se não houver isolamento, serialize-os com o coordenador.

## Arquivos e recursos compartilhados

Exigem um responsável explícito por rodada de trabalho:

- `src/lib/i18n/dictionaries.ts`: todas as novas chaves em pt/en/es/fr.
- Contratos em `src/features/*/contracts.ts`, `src/lib/domain/` e infraestrutura em
  `src/lib/`: definir o contrato e a ordem de integração antes dos consumidores.
- `package.json`, `pnpm-lock.yaml`, configurações Next.js/TypeScript/Vitest/ESLint,
  `.github/`, `vercel.json`, `AGENTS.md` e `.codex/`: edição coordenada.
- `supabase/migrations/`: reservar nomes e ordem de dependência; criar novas
  migrações, preservando as já aplicadas. O coordenador verifica a ordem combinada.
- `supabase/seed.sql`: gerar uma vez após integrar o conteúdo; não editar manualmente.
- Recursos externos e browser: um responsável por projeto, deployment, sessão de
  teste ou aba que estiver sendo alterada. Não usar testes reais como dados descartáveis.

Não escreva segredos, respostas pessoais ou links de recuperação nas fichas,
mensagens de delegação ou entregas. Use identificadores de fixtures sintéticas e
evidências sanitizadas. Uma instrução de revisão sem edição não cria outro sandbox:
subagentes herdam as permissões do pai, e políticas administradas continuam valendo.
Uma recusa de segurança não autoriza tentar outro agente, ferramenta ou navegador
para obter o mesmo acesso bloqueado.

## Entrega, revisão e integração

Use o [modelo de entrega](templates/agent-handoff.md). O coordenador confere:

1. Objetivo e critérios de aceitação atendidos, diff limitado aos caminhos atribuídos
   e alterações preexistentes preservadas.
2. Evidências com comando, resultado, ambiente e SHA ou estado do diff testado.
   Diferencie testes locais, integração com banco e aceitação em serviço hospedado.
3. Revisão independente de mudanças de segurança, pagamentos, consentimento, scoring
   ou migração. O revisor relata problema, impacto, arquivo/linha e reprodução; o
   implementador corrige e devolve a mudança para nova revisão.
4. Verificações do projeto sobre o resultado integrado:

   ```bash
   pnpm format:check
   pnpm lint
   pnpm typecheck
   pnpm test
   pnpm build
   pnpm smoke
   ```

   Execute tipos antes do build, sem rodar ambos simultaneamente no mesmo checkout.
   O smoke inicia um servidor sobre o build existente. Se testes com banco forem
   pulados localmente, registre isso: a CI exige o banco com
   `REQUIRE_INTEGRATION_DB=true` e não deve aceitar essa lacuna como aprovação.
   Alterações apenas de documentação/configuração de agentes precisam de formatação,
   sintaxe TOML, referências e revisão de permissões; não exigem repetir build da
   aplicação sem mudança de runtime.

5. Revise `git diff`, `git diff --cached` se houver stage e o status final. Commits
   ficam restritos à tarefa. Crie PR em draft contra a base acordada quando houver
   pedido de PR; não publique automaticamente como parte da configuração multiagente.

O coordenador encerra a tarefa somente após validar o conjunto. Uma alteração
aprovada em revisão ou um deployment READY não comprovam o funil comercial completo.
Deploy de Production, alterações hospedadas, cobranças reais, comunicação externa e
mudanças de acesso continuam sujeitos à autorização específica aplicável.

## Exemplo de pedido

```text
Use o protocolo de docs/ai/MULTI_AGENT.md para implementar <objetivo>.
O agente principal coordena. Delegue o mapeamento a meqyro_explorer,
divida backend/frontend por arquivos depois de fixar o contrato e use
meqyro_reviewer para revisar o diff integrado. Registre tarefas e evidências.
Preserve a branch base acordada e as alterações preexistentes.
```
