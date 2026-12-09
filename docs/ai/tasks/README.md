# Registro de tarefas multiagente

O coordenador mantém este registro para cada rodada de desenvolvimento. As linhas
representam tarefas registradas neste protocolo, não todo o backlog do Meqyro.
Os documentos antigos em `.agents/tasks/` são referências históricas e não indicam
automaticamente o estado atual do produto.

Crie `<id>.md` a partir de [agent-task.md](../templates/agent-task.md) e registre a
entrega com [agent-handoff.md](../templates/agent-handoff.md). Use IDs únicos por
rodada, por exemplo `2026-12-09-couple-01`. Não mantenha dados pessoais ou secrets.

## Tarefas

| ID / ficha                                              | Papel e responsável                                                    | Estado | Dependências                 | Caminhos reservados             | Branch / SHA base                       |
| ------------------------------------------------------- | ---------------------------------------------------------------------- | ------ | ---------------------------- | ------------------------------- | --------------------------------------- |
| [2026-12-09-agents-review](2026-12-09-agents-review.md) | Revisor: `review_multi_agent_structure`; coordenador: agente principal | `done` | Estrutura inicial disponível | Nenhum; revisão somente leitura | `codex/production-recovery` / `56ba021` |

## Estados e responsabilidade

- `planned`: escopo ou dependências em definição.
- `ready`: contrato e arquivos atribuídos; dependências concluídas.
- `in_progress`: um agente está trabalhando nos caminhos reservados.
- `blocked`: impedimento concreto registrado com próxima ação e responsável.
- `in_review`: entrega disponível; arquivos continuam reservados para correções.
- `done`: coordenador integrou, revisou e validou os critérios de aceitação.
- `cancelled`: execução encerrada e recursos conferidos pelo coordenador.

Somente o coordenador altera a tabela. Não redistribua os arquivos de uma tarefa
enquanto seu escritor anterior estiver ativo. Arquive rodadas encerradas mantendo
fichas e evidências; não use status `done` para encobrir validações pendentes.
