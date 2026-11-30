# Emenda do consultor (30/11/2026): fase 1 sem teste humano

Pedido do Rodrigo em 30/11/2026. Vale para as SPECs 1-001 a 1-007, o `fase.md`, o índice, o `AGENTS.md` e as próximas fases. Quando houver diferença, esta emenda prevalece sobre o texto deles. Não muda escopo nem as regras do produto (por exemplo: nada é publicado sem aprovação registrada no sistema).

## O que muda

1. **Nenhuma tarefa ou SPEC espera teste, "testei, pode seguir", opinião ou aceite do escritório.** Sai a regra do `AGENTS.md` que pedia teste humano depois de cada tarefa e só deixava marcar `[x]` depois dele. As tarefas seguem em sequência, sem pedir autorização entre elas.
2. **A prova é a automática da SPEC:** RED, GREEN e REGRESSÃO do TDD, feitos pelo Maestro com itens e usuários de teste e registrados em `05_entregas/`. As SPECs 1-001 a 1-006 ganharam `## Teste do cliente: Não se aplica`.
3. **SPEC-1-007:** saem o teste humano CL-009 e o CA-1-25. O caminho completo (CA-1-23) é provado pelo Maestro, no navegador automatizado, com pauta, revisores e link de teste no formato do Instagram, mais a regressão das bordas (CA-1-24). O primeiro carrossel real é uso normal do escritório: aprovar e publicar quando quiser, sem travar a fase.
4. **Tarefa dispensada:** "Contar o que gostaram e o que não gostaram do sistema" (CL-009) foi marcada `[x]` com a nota, mantendo o id do portal.
5. **Ação que só o escritório pode fazer é acesso, não teste.** Pedir uma vez e seguir no que não depende disso:
   - conta de administrador para cadastrar as pessoas reais e marcar quem aprova (cef32408); enquanto isso, a regra é provada com usuários de teste;
   - logo e cores do escritório (31a5c467); sem eles, a geração de imagens avisa o que falta e o resto segue.
6. **Tarefas do consultor** (revisar as provas e a call de fechamento) ficam com ele e não travam o Maestro.
7. **Estado do agente:** `aguardando_teste` vazio; a próxima tarefa (cef32408) segue sem pedir autorização.
