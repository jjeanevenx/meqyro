# Execução da homologação

Supabase HML: `zfdipjfgzkaqcbudfzub`. Hosting: Vercel, equipe MEQYRO, projeto `meqyro`. Os domínios `meqyro.com` e `meqyro.com.br` são destinados a Production; não usar credenciais live na homologação.

## Estado confirmado em 08/12/2026

O candidato funcional atual é `5cc5bc9`, no PR draft [#11](https://github.com/jjeanevenx/meqyro/pull/11); o PR #1 já foi integrado à development. O pull confirmou a branch atualizada. A CI [45757698838](https://github.com/jjeanevenx/meqyro/actions/runs/45757698838) passou com **640 testes em 81 arquivos**, banco real obrigatório, migrations/seed, tipos, lint, formatação, build e smoke. Inclui a regressão de consentimento retirado seguido de repetição do resgate CoupleDNA.

O endereço protegido estável aponta para `dpl_3NLDabohqJDCU4y1XiF8twC2rQDN`, derivado `cd5eda973428` do candidato; apenas o cron foi removido para o Preview Hobby. O deployment está READY. Isso não encerra o aceite hospedado: ao retomar CoupleDNA, duas consultas GET `/rest/v1/quiz_sessions` retornaram **HTTP 526**, confirmado nos logs de edge da Supabase. A consulta administrativa confirmou que a sessão de teste continua COMPLETED e possui resultado; o projeto reporta ACTIVE_HEALTHY. A falha de validação SSL da origem precisa ser investigada pelo provedor. Não reduzir validação TLS nem alterar RLS, credenciais ou dados para contornar esse erro.

Em 08/12, após autorização e login do usuário, o painel confirmou o envio do chamado para `meqyro-hml`, categoria APIs/client libraries, JavaScript/Database, prioridade Normal. A opção de acesso adicional ao projeto ficou desativada e não houve anexos. A resposta será enviada a `admin@meqyro.com.br`; o painel não exibiu número do chamado. Comprovante: `supabase-support-sent-2026-12-08.jpg`, fora do repositório.

Uma rechecagem posterior no Chrome abriu a comparação premium e o controle de download da tentativa existente. O banco confirmou o pedido anterior `MQ-BR-20261127-BBD1B4` FULFILLED com tentativa Stripe TEST; nenhuma nova cobrança foi criada. Isso não comprova webhook: há zero eventos de pagamento registrados para esse pedido. A causa do erro SSL não foi confirmada pelo provedor nem se declara estabilidade a partir de uma leitura bem-sucedida.

Continuam pendentes a retirada/reconcessão de autorização em dois navegadores (Edge indisponível para a ferramenta na retomada), webhook TEST assinado/repetição, classificação de spam e os gates operacionais/Production. Nenhum consentimento foi alterado nessa rechecagem. O diagnóstico original e o recibo sanitizado do envio permanecem fora do repositório. Referência do código HTTP: [Cloudflare 526](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-526/).

## Histórico de 20–21/11/2026

O candidato `5b06652` está no PR [#1](https://github.com/jjeanevenx/meqyro/pull/1), ainda draft, com CI completa aprovada: 611 testes em 78 arquivos, replay de banco vazio, build e smoke. O Preview protegido `https://meqyro-git-development-meqyro.vercel.app` serve o derivado `223bff0e750a`; somente o cron foi retirado do derivado para permitir o build no Hobby. A configuração de cinco minutos permanece no candidato de produção.

MoneyDNA foi concluído nos quatro idiomas, e os quatro aliases tiveram entrega real confirmada. Uma compra Stripe TEST confirmou pedido e grant por consulta autenticada à Stripe, mas não comprovou webhook. O sandbox não tinha destino cadastrado. A entrega do relatório premium recebeu 401 da função HML, aguardando sincronização privada de `REPORT_DELIVERY_SECRET` entre os dois provedores e novo deployment. Não declarar webhook, anexo premium, PDF baixado, recuperação em segundo navegador ou CoupleDNA bilateral aceitos antes de validar essas etapas.

Atualização de 21/11: a sincronização de entrega funcionou após o redeploy Preview `dpl_FpN4oi7yJL57d86tkZbMEUp7xAcb`, mesmo commit funcional. O endereço estável foi atualizado. O pedido TEST existente enviou seu relatório e a repetição da consulta não reenviou a mensagem. A Hostinger confirmou entrega, mas classificou a mensagem premium como spam. Verificar cabeçalhos, PDF e recuperação; não considerar caixa principal aprovada. Webhook TEST e demais cenários acima permanecem pendentes.

## Preparar o ambiente

1. Confirmar que o banco é destinado à homologação, conferir histórico de migrations e fazer backup. Aplicar somente migrations pendentes, em ordem; não resetar nem editar migrations existentes. Investigar convites ativos duplicados antes dos novos índices, preservando participantes e consentimentos. Não aplicar seed cegamente sobre dados existentes.
2. Configurar variáveis de Preview conforme `.env.example`: URL HTTPS estável do ambiente, Supabase público e segredos de servidor, Stripe TEST, webhook, segurança de tokens, administração, reconciliação e entrega. Nunca colocar segredo em `NEXT_PUBLIC_*`.
3. Configurar na Supabase Function o SMTP Hostinger conforme `hostinger-email.md` e `REPORT_DELIVERY_SECRET` de pelo menos 32 caracteres, igual ao servidor. Aplicar também a migração de reserva SMTP. Publicar `deliver-report` no projeto correto e verificar autenticação própria, destinatário, grant e prevenção de envios simultâneos por pedido/sessão.
4. Registrar webhook Stripe TEST assinado apontando para o deployment. Conferir que a proteção do Preview permite essa chamada sem remover indiscriminadamente a proteção das demais rotas.
5. Executar tipagem, lint, formatação, testes com `REQUIRE_INTEGRATION_DB=true`, build e smoke. Publicar Preview vinculado ao projeto correto e registrar commit/deployment e CI. Usar a URL HTTPS do próprio ambiente antes do build para convites, e-mails e recuperação.
6. Testar reconciliação pela rota autenticada do ambiente; conferir suporte de agendamento no Preview e plano antes de depender de execução automática.

As migrations recentes de comprador/entrega e correção da fila são `20261004223516_buyer_entitlements_couple_delivery.sql` e `20261005023718_report_queue_latest_entitlement.sql`. Conferir RLS e grants com `docs/audits/homologation-release-security-query.sql` e exposição do schema `meqyro` no Data API.

## Aceite remoto

- [ ] Sete quizzes × quatro idiomas: conclusão, resultado parcial, compra TEST, relatório, download, recebimento em caixa postal e recuperação.
- [ ] BrainRank e FocusStyle: três lembranças dentro dos totais de 24/20; observação breve neutra e recarga sem prolongamento do estímulo.
- [ ] Stripe: sucesso, recusa, cancelamento, duplicação, confirmação antecipada e reembolso; testar BR/US/EU/GB independentemente do idioma.
- [ ] Pacotes: concluir outro teste após a compra, reconhecer acesso e entregar cada relatório sem duplicação.
- [ ] CoupleDNA em dois navegadores: convite, ambos os consentimentos, pagamento antes/depois da conclusão do parceiro, comparação e retirada de autorização.
- [ ] Celular e desktop: perguntas, progresso, checkout e relatório sem cortes ou rolagem horizontal.
- [ ] Revisão humana dos textos e promessas comerciais; nenhum diagnóstico clínico ou acesso vitalício.
- [ ] Operação: logs sem dados sensíveis, falha/reenvio de e-mail, reconciliação e rollback de deployment.

Uma compra habilita a comparação para os dois participantes; e-mail ao comprador. O relatório bilateral exige ambos os testes concluídos e autorizações ativas. Retirar autorização bloqueia comparação online, mas não recolhe anexos já enviados. Cookies não atravessam automaticamente os dois domínios: testar recuperação ao mudar de domínio.

Somente após aceite preparar abertura de vendas. Rollback de deployment não reverte banco; correções exigem novas migrations, sem reset ou exclusão de dados.
