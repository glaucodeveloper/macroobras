# Casos de uso do MacroObras

Fluxos propostos para o piloto. Valide papéis, regras e exceções nas [entrevistas individuais](04-interviews.md). Registre resultados no [roteiro de aceitação](03-pilot-acceptance.md).

| Caso de uso | Ator principal | Requisitos | Testes |
|---|---|---|---|
| UC-01 — Cadastrar obra e importar orçamento | Administrador de obras | RF-01 | AT-01 |
| UC-02 — Administrar e verificar acesso por obra | Administrador de obras | RF-02, RNF-02 | AT-02 |
| UC-03 — Programar e atribuir um serviço | Engenharia de planejamento | RF-03 | AT-03 |
| UC-04 — Enviar diário de obra com evidências | Colaborador de campo | RF-04, RNF-01 | AT-03, AT-07 |
| UC-05 — Oficializar a medição | Revisor de medição | RF-05, RF-06 | AT-04, AT-05 |
| UC-06 — Emitir relatório de medição | Revisor de medição | RF-07, RNF-01 | AT-06 |
| UC-07 — Restaurar registros da obra | Operador de TI | RNF-03 | AT-08 |

Veja UC-08 a UC-11 em [gestão de arquivos e automação](06-files-and-automation.md).

## UC-01 — Cadastrar obra e importar orçamento

**Gatilho:** orçamento aceito. **Pré-condições:** administrador autorizado e planilha no formato acordado.

1. O administrador cria ou abre a obra e seleciona a planilha.
2. O sistema valida códigos, unidades, quantidades, valores e total.
3. O administrador confere itens e total e confirma a importação.
4. O sistema grava a base e exibe os itens.

**Exceções:** indicar linhas inválidas e preservar a base gravada. Encaminhar revisões segundo D-01.

**Sucesso:** o total concilia com a origem e os itens ficam disponíveis ao planejamento.

## UC-02 — Administrar e verificar acesso por obra

**Gatilho:** entrada, mudança ou saída de colaborador. **Pré-condições:** administrador autorizado e identidade disponível para teste.

1. O administrador seleciona colaborador, obra e papel.
2. O sistema grava a atribuição e aplica as permissões a dados e ações.
3. O colaborador entra e abre a obra atribuída.
4. O administrador revoga o acesso ao fim da atribuição.

**Exceções:** bloquear ações e obras restritas pela navegação e por acesso direto. Aplicar a regra de sessão ativa.

**Sucesso:** o trabalho autorizado fica acessível e a revogação segue D-02.

## UC-03 — Programar e atribuir um serviço

**Gatilho:** serviço pronto para programação. **Pré-condições:** item existente e colaborador elegível para a obra.

1. O planejador seleciona obra e item, define o serviço e marca a data.
2. O planejador atribui o colaborador e salva.
3. O aplicativo de campo exibe a atribuição no dia programado.

**Exceções:** aplicar as regras de dependência bloqueada, conflito ou reatribuição. Confirmar destinatários das alterações na INT-02.

**Sucesso:** os dois papéis veem o mesmo serviço e a mesma data.

## UC-04 — Enviar diário de obra com evidências

**Gatilho:** registro de serviço executado. **Pré-condições:** acesso à obra e dia e serviço identificados.

1. O colaborador registra quantidade ou progresso, observações e evidências.
2. Confere o vínculo da foto com o serviço e envia.
3. O aplicativo exibe a situação do envio e o revisor abre o registro com a evidência.

**Exceções:** exibir falha ou interrupção. No reenvio, manter um único registro completo ou indicar a falha. Encaminhar rejeições conforme D-03.

**Sucesso:** o escritório identifica obra, serviço, data, autoria, valor declarado e evidência.

## UC-05 — Oficializar a medição

**Gatilho:** revisão do diário para medição oficial. **Pré-condições:** registro e item existentes e revisor autorizado.

1. O revisor confere a evidência e fecha o diário pelo fluxo aprovado.
2. Confirma o percentual acumulado e oficializa.
3. O sistema registra diário, item, percentual, ator e data e recalcula o avanço ponderado.
4. O revisor concilia o resultado com orçamento e registros por item.

**Exceções:** bloquear diário aberto ou ação sem autorização. Repetições mantêm um único efeito oficial. Correções preservam histórico e justificativa.

**Sucesso:** os valores oficiais aparecem no item e na obra e são rastreáveis ao diário.

## UC-06 — Emitir relatório de medição

**Gatilho:** necessidade de emitir relatório de um período. **Pré-condições:** medições oficiais disponíveis e papel emissor aprovado.

1. O revisor seleciona obra e período.
2. O sistema reúne medições por item e referências às evidências.
3. O revisor concilia totais e emite.
4. Confere o registro oficial em outro dispositivo autorizado.

**Exceções:** seguir D-05 para aprovação ausente, divergência ou correção após emissão. Preservar identificação do relatório e dos registros de origem.

**Sucesso:** o relatório concilia com a medição e os dados acordados persistem entre dispositivos.

## UC-07 — Restaurar registros da obra

**Gatilho:** simulação de recuperação ou perda de dados. **Pré-condições:** cópia aprovada, autorização e destino isolado.

1. TI identifica o ponto de restauração e recupera dados e anexos de teste.
2. Engenharia compara orçamento, diário, evidências e medição com o conjunto conhecido.
3. TI anota duração, perda de dados em relação ao ponto de restauração e divergências.

**Exceções:** manter restauração incompleta isolada e informar o responsável.

**Sucesso:** os registros recuperados conciliam nos limites de D-06.
