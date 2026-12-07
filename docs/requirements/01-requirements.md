# Requisitos de referência

**Situação:** minuta para validação. **Escopo:** operações internas do cadastro da obra à medição oficial e os processos de apoio.

A [gestão de arquivos](06-files-and-automation.md) é requisito de base. As regras de revisão, acesso e vínculo com registros sustentam os utilitários automatizados.

## Objetivos e papéis

Engenharia e planejamento precisam de uma base comum de quantidades, custos e sequência dos serviços. A equipe de campo registra execução e evidências. Um revisor autorizado oficializa a medição com rastreabilidade. A gestão concilia o resultado com o orçamento.

Confirme quem assume administração, planejamento, campo, revisão de medição, compras, almoxarifado, financeiro, RH e TI. Registre as delegações e a autoridade de aprovação.

## Evidências do projeto

- O [README](../../README.md) descreve administração em desktop, aplicativo de campo e servidor local para colaboradores. Inclui cadastro de obra, importação, acesso por obra, rotinas, cronograma e evidência por câmera.
- O [registro de rotas](../../frontend/src/pages/route-registry.js) contém telas de compras, estoque, visitas, chamados, financeiro e RH.
- A [auditoria v51](../PENDENCIAS_REQUISITOS_V51.md) registra pendências em calendário, ordens de compra, RH e persistência no servidor. Reconfirme no ambiente do escritório.
- O [cálculo de medição](../../frontend/src/core/work-metrics.js) usa a última oficialização não cancelada de cada item e pondera o resultado pelo orçamento. O [controlador do diário](../../frontend/src/core/app-controller.js) verifica o fechamento antes da oficialização.

## Requisitos propostos para o piloto

| ID | Requisito | Aceitação observável |
|---|---|---|
| RF-01 | Cadastrar a obra e importar planilha com itens identificáveis, unidades, quantidades e valores. | A lista é rastreável e o total confere. Linhas inválidas ou duplicadas são apontadas e a base já gravada permanece consistente. |
| RF-02 | Conceder e revogar acesso por obra e papel. | A obra autorizada fica disponível. Acesso indevido é negado na navegação e em solicitação direta. A revogação segue a regra de sessão aprovada. |
| RF-03 | Programar serviços por obra e data, com responsáveis, dependências e liberações aplicáveis. | O colaborador vê o serviço no dia previsto. Alterações seguem as regras aprovadas de conflito e notificação. |
| RF-04 | Registrar serviço no diário com obra, data, item, quantidade ou progresso e evidência vinculada. | O revisor identifica serviço, autoria, data e foto correspondente. |
| RF-05 | Fechar o diário e oficializar a medição acumulada por item com as permissões aprovadas. | Diário aberto e papel não autorizado geram bloqueio. A oficialização registra diário, item, revisor, data e valor. |
| RF-06 | Exibir peso orçamentário, percentual acumulado, valor executado e avanço ponderado. | Cálculo independente confere com item, obra e exportação. Repetir a operação mantém o resultado consistente. |
| RF-07 | Emitir relatório com obra, período, origem dos dados e responsável pela emissão. | O revisor concilia o relatório com a medição oficial e recupera as evidências previstas. |
| RNF-01 | Preservar dados oficiais nos dispositivos e no servidor e sinalizar falhas de gravação. | Após reinício e em segundo dispositivo autorizado, os dados coincidem com a fonte oficial. |
| RNF-02 | Proteger CPF, registros de acesso e fotos por regras de acesso, retenção e descarte. | Permissões e exportações seguem a matriz aprovada. O responsável pelos dados valida as regras de retenção e descarte. |
| RNF-03 | Recuperar dados operacionais e anexos de cópia de segurança. | O teste de restauração concilia obra, diário, medição e evidências nos limites aprovados. |

## Medição e vínculos

Peso orçamentário = orçamento do item ÷ orçamento da obra × 100. Valor executado = orçamento do item × percentual acumulado oficial ÷ 100. Avanço da obra = soma dos valores executados ÷ orçamento da obra × 100. Confirme arredondamento, aditivos, orçamento zero, conversão de unidades e correções de períodos encerrados. Veja o [exemplo do piloto](03-pilot-acceptance.md).

Vincule obra, orçamento e itens. Relacione o serviço à programação e o diário à autoria e às evidências. Relacione a oficialização ao item, diário e período. Confirme quais identificadores permanecem estáveis na exportação, reimportação e revisão.

## Processos de apoio

- **Compras e estoque.** Percorra solicitação, aprovação, ordem, recebimento, divergência, movimentação e repasse ao financeiro.
- **Visitas e chamados.** Identifique responsáveis por agenda, constatação, ação corretiva e encerramento com evidência.
- **Financeiro e RH.** Confirme os sistemas de origem, dados compartilhados e acesso às informações de pessoal.
- **Controle documental.** Confirme o fluxo de desenhos, revisões, documentação conforme construído e registros técnicos. Identifique o sistema responsável por cada registro.
- **Implantação.** Confirme conectividade, persistência compartilhada, cópias de segurança e responsáveis por Archive, OKF e Llama local.
