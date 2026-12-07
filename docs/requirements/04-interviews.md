# Entrevistas individuais de requisitos

Entreviste uma pessoa por vez. Reserve 30 a 45 minutos. Peça que a pessoa reconstrua um caso recente com os registros que usou, incluindo uma exceção e um repasse. Leia o resumo para conferência. Guarde fichas e evidências no ambiente restrito do escritório.

## Ficha

| Campo | Registro |
|---|---|
| ID da entrevista, papel, data e entrevistador | |
| Obra ou cenário por código de referência | |
| Gatilho, entradas e sistema de origem | |
| Etapas e destinatário do repasse | |
| Decisão, aprovador e evidência | |
| Exceção, frequência, impacto e solução atual | |
| Resultado esperado e modo de verificar | |
| Referência da evidência e responsável pelo acesso | |
| IDs de casos de uso e requisitos | |
| Dúvida, responsável e data de confirmação | |
| Data da revisão com participante e correções | |

Marque cada achado como **Relatado**, **Observado em evidência** ou **Proposto**. Preserve relatos divergentes até decisão do responsável. Vincule a decisão ao [registro de oficinas](02-workshops.md).

## Roteiros

### INT-01 — Orçamento e administração de obras

1. Abra um orçamento e mostre os campos de obra, item, unidade, quantidade e valor. Quem atribui o código?
2. Mostre um código repetido, um campo ausente e uma revisão. Quem decide entre rejeitar, corrigir e substituir?
3. Como você confere o total e liga um item alterado a registros anteriores?

**Registrar:** estrutura anonimizada, conciliação e aprovação de aditivos. **Vínculos:** UC-01, RF-01, D-01.

### INT-02 — Engenharia de planejamento

1. Como um item do orçamento vira tarefa de campo? Quem a recebe e como descobre alterações?
2. Mostre um serviço bloqueado por dependência e um choque de agenda entre equipes. Quem aprovou a solução?
3. Em que momento o serviço pode entrar no diário?

**Registrar:** serviço programado, exceção e repasse. **Vínculos:** UC-03, RF-03.

### INT-03 — Colaborador de campo ou encarregado

1. Mostre como localiza a obra e registra serviço, quantidade, foto e interrupção.
2. O que faz sem sinal, com falha no envio ou com lançamento já feito por outra pessoa?
3. Como confirma o recebimento pelo escritório e corrige um lançamento rejeitado?

**Registrar:** evidência mínima, reenvio e correção. **Vínculos:** UC-02, UC-04, RF-02, RF-04, D-02, D-03.

### INT-04 — Revisão de medição e aprovação de engenharia

1. Como confere evidências, fecha o diário e estabelece o acumulado de um item?
2. Mostre uma correção depois da emissão. Quem autoriza e quais dados ficam no histórico?
3. Concilie um relatório com orçamento e diário. Quais campos e totais determinam a aceitação?

**Registrar:** autoridade, exemplo de cálculo, período e correção. **Vínculos:** UC-05, UC-06, RF-05 a RF-07, D-04, D-05.

### INT-05 — Administração e TI

1. Como concedem, limitam e revogam acesso? O que deve ocorrer com sessões ativas?
2. Onde fica o registro oficial e como confirmar a informação em outro dispositivo?
3. Mostre uma restauração recente ou descreva a recuperação esperada. Quem pode ler, exportar e excluir fotos e dados de identidade?

**Registrar:** matriz de acesso, revogação, dados oficiais e evidência de restauração. **Vínculos:** UC-02, UC-07, RNF-01 a RNF-03, D-02, D-06.

### INT-06 — Compras, almoxarifado, financeiro e RH

Entreviste os papéis separadamente. Siga um registro recente, o repasse e uma falha ou atraso. Pergunte qual sistema é responsável pelo registro, quais campos podem ser compartilhados e se o fluxo entra no piloto.

**Registrar:** um repasse e uma exceção por papel. **Vínculo:** D-07. Detalhe o caso de uso após confirmar escopo e responsáveis.

Use INT-07 a INT-10 em [gestão de arquivos e automação](06-files-and-automation.md) para controle documental, liberação de revisões, geração de pacotes e recuperação.
