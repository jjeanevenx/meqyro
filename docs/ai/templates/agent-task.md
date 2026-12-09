# Tarefa: <ID> — <título>

## Coordenação

- Pedido de origem / objetivo do usuário:
- Coordenador:
- Agente / papel:
- Estado: `planned` / `ready` / `in_progress` / `blocked` / `in_review` / `done` / `cancelled`
- Dependências (IDs; `nenhuma` se independente):
- Modo: checkout compartilhado / worktree isolado
- Diretório absoluto:
- Branch da tarefa / branch de integração:
- SHA base:
- Última atualização:

## Resultado esperado

Descreva a mudança de comportamento verificável e seus limites. Liste os critérios
de aceitação antes de iniciar a implementação.

- [ ] <critério observável>

## Escopo de edição

- Arquivos ou diretórios autorizados (caminhos relativos explícitos):
- Arquivos necessários apenas para leitura:
- Arquivos compartilhados reservados e responsável por cada um:
- Fora do escopo:
- Alterações preexistentes a preservar (status inicial, sem valores de secrets):

O papel não concede acesso a arquivos fora desta lista. Se houver conflito ou
necessidade de ampliar o escopo, avisar o coordenador antes de editar. No checkout
compartilhado, somente o coordenador executa operações Git que alteram estado.

## Contratos e referências

- `AGENTS.md` e `docs/ai/MULTI_AGENT.md`:
- Documentos da área:
- Símbolos, endpoints e tipos envolvidos:
- Contrato acordado com tarefas dependentes:
- Ordem de integração / migrações:

## Validação combinada

| Verificação | Comando ou procedimento | Executor / ambiente                                 | Evidência esperada |
| ----------- | ----------------------- | --------------------------------------------------- | ------------------ |
| <cenário>   | <comando>               | <responsável; banco/porta reservados se necessário> | <resultado>        |

Reserve com o coordenador comandos que escrevem caches, builds, seeds ou banco.
Use dados sintéticos. Autorizações de serviços externos devem ser citadas, nunca
presumidas; não incluir credenciais, cookies, respostas pessoais ou links privados.

## Entrega

- Usar [agent-handoff.md](../templates/agent-handoff.md) como formato de resposta ao coordenador.
- O coordenador pode salvar a entrega em `docs/ai/tasks/<id>-handoff.md`.
- Bloqueios, lacunas e revisão pendente:
- Responsável que assume após a entrega:
