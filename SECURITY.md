# Política de Segurança

Este documento define como vulnerabilidades de segurança devem ser reportadas e tratadas no projeto **MLK Up (eComm+)**.

## Versões e escopo de suporte

Atualmente, o projeto segue um fluxo de entrega contínua (sem versionamento semântico público por release). A política de suporte é por **ambiente/branch ativo**:

| Linha | Suporte de segurança | Observações |
| --- | --- | --- |
| Produção atual (`main`) | ✅ Suportada | Recebe correções de segurança ativas. |
| Deploy mais recente em produção | ✅ Suportado | Correções são aplicadas no próximo deploy oficial. |
| Branches de feature/hotfix locais | ⚠️ Melhor esforço | Não são consideradas canal oficial de suporte. |
| Qualquer snapshot/commit antigo fora de produção | ❌ Não suportado | Atualize para a linha atual antes de solicitar correção. |

Se no futuro houver releases versionadas, esta seção será atualizada para refletir janelas de suporte por versão.

## Como reportar uma vulnerabilidade

Envie um relatório privado para: **contato@mlkup.com.br**

Assunto recomendado: **`[SECURITY] Relato de vulnerabilidade - MLK Up`**

Inclua, sempre que possível:
- descrição técnica da vulnerabilidade;
- passos de reprodução;
- impacto esperado (confidencialidade, integridade, disponibilidade);
- evidências (logs, payloads, prints, PoC);
- sugestão de correção/mitigação.

## SLA de resposta e janela de correção

### Primeira resposta
- **Até 2 dias úteis** para confirmação de recebimento e triagem inicial.

### Atualizações durante o tratamento
- Atualizações de status em até **5 dias úteis** enquanto o caso estiver aberto.

### Meta de correção por severidade
- **Crítica:** mitigação inicial em até **72 horas**; correção definitiva em até **7 dias corridos**.
- **Alta:** correção em até **15 dias corridos**.
- **Média:** correção em até **30 dias corridos**.
- **Baixa:** correção em até **90 dias corridos** ou conforme priorização de roadmap.

Os prazos podem variar em casos de dependências externas (ex.: provedores third-party), mas a equipe mantém comunicação ativa durante todo o processo.

## Escopo coberto por esta política

Esta política cobre vulnerabilidades relacionadas a:
- **Frontend web/PWA** (código em `src/`);
- **Supabase Edge Functions** (código em `supabase/functions/`);
- **Banco de dados e migrations** (arquivos em `supabase/migrations/`, incluindo políticas RLS, triggers e RPCs);
- fluxos de autenticação/autorização e integração entre frontend e backend Supabase.

Fora de escopo:
- falhas exclusivas de serviços de terceiros sem impacto explorável no contexto do projeto;
- problemas que dependam de dispositivo comprometido/local sem relação com vulnerabilidade da aplicação.

## Divulgação responsável

Pedimos que **não haja divulgação pública** (issues públicas, redes sociais, blog, imprensa ou similares) antes de:
1. a correção (ou mitigação efetiva) estar em produção; e
2. a equipe autorizar a divulgação coordenada.

Relatórios enviados de boa-fé, com tempo razoável para correção, são tratados como colaboração responsável.

## Reconhecimento a pesquisadores

Quando desejado pelo pesquisador, a equipe reconhece contribuições válidas de segurança:
- agradecimento nominal em comunicado de correção/changelog; ou
- reconhecimento privado por e-mail, se preferir não divulgação pública.

Não há programa de bug bounty financeiro formal neste momento.
