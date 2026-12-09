# Entrega: <ID> — <título>

- Agente / papel:
- Data:
- Diretório e branch:
- SHA base / SHA entregue (ou `diff não commitado`):
- Estado: pronto para revisão / bloqueado / cancelado

## Resultado

Explique o comportamento entregue e quais critérios de aceitação foram atendidos.
Não declare integração, commit, deploy ou teste que não tenha ocorrido.

## Alterações

| Arquivo   | Mudança e motivo |
| --------- | ---------------- |
| <caminho> | <descrição>      |

- Contratos afetados / compatibilidade:
- Migrações ou conteúdo gerado (se houver):
- Alterações fora do escopo: nenhuma / <explicação ao coordenador>

## Evidências

| Verificação | Comando / procedimento | Resultado                                | Ambiente e revisão testada        |
| ----------- | ---------------------- | ---------------------------------------- | --------------------------------- |
| <cenário>   | <comando>              | passou / falhou / não executado / pulado | <local/CI/hospedado, SHA ou diff> |

Para falhas, indique reprodução e impacto. Diferencie testes unitários, banco
local, aceitação no navegador e serviços externos; não equipare um ao outro.
Inclua somente logs sanitizados e referências acessíveis ao coordenador.

## Revisão e continuidade

- Achados do revisor e correções:
- Limitações / verificações ainda necessárias:
- Conflitos ou arquivos compartilhados que precisam de integração:
- Próxima tarefa / responsável:
- Recursos ainda ocupados (processos, portas, banco, worktree):
- Recursos liberados e limpeza realizada:

O coordenador valida o resultado combinado e atualiza o registro. Não remover
worktrees, encerrar serviços alheios ou restaurar arquivos de outro agente.
