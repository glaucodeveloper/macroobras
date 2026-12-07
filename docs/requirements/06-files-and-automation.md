# Gestão de arquivos e utilitários automatizados

A gestão de arquivos é requisito de base do MacroObras. Os utilitários usam arquivos cadastrados e revisões identificadas. As entrevistas definem regras de operação e prioridades. O [README do MacroObras](../../README.md) registra o arquivo da instalação e a transferência local como ponto de partida do levantamento.

## Requisitos de referência

| ID | Requisito | Resultado observável |
|---|---|---|
| ARQ-01 | Cadastrar, classificar, pesquisar e recuperar arquivos por obra, disciplina, tipo, situação e identificador. Registrar nome de origem, responsável e datas. | A equipe encontra o desenho, planilha, relatório ou foto pelos metadados e abre o arquivo correto. |
| ARQ-02 | Preservar histórico e liberar uma revisão escolhida. Vincular arquivos a diário, medição, compra ou entrega técnica. | A revisão vigente fica clara. Versões anteriores são recuperáveis e vínculos históricos abrem a revisão original. |
| ARQ-03 | Controlar leitura, alteração, aprovação, exportação e arquivamento por obra e papel. Registrar autoria e data das ações controladas. | O usuário atua no escopo autorizado. Busca, acesso direto, exportação e automação aplicam as permissões. |
| ARQ-04 | Preservar originais e vínculos em cópias, restauração e arquivamento. Aplicar retenção e recuperação aprovadas. | O operador restaura uma obra de teste e concilia arquivos, revisões, metadados e vínculos. |
| AUT-01 | Validar arquivos recebidos e sugerir classificação e nomes conforme regras aprovadas. | O operador confere metadados, destino e conflitos antes de confirmar. Informações ausentes ou ambíguas ficam em revisão. |
| AUT-02 | Gerar lista de documentos e pacote das revisões liberadas escolhidas, com relação dos arquivos incluídos. | O pacote contém as versões autorizadas da relação. A execução informa conclusão, exceções e local do resultado. |
| AUT-03 | Montar pacote de evidências por obra e período, ligando o relatório oficial às evidências de diário e suas revisões. | O revisor concilia a relação com os registros oficiais e detecta ausências antes de emitir. |
| AUT-04 | Rastrear entradas, versões, saídas, situação e erros das execuções. Recuperar interrupções e evitar efeitos duplicados em novas tentativas. | Execuções parciais ficam visíveis. A repetição produz um único resultado aceito e mantém referências e originais recuperáveis. |

As propostas para o primeiro piloto são triagem de arquivos recebidos, geração de pacotes documentais e montagem de evidências para medição. Confirme a ordem nas entrevistas. A validação inicial usa início manual. Agendamentos, gatilhos, aprovações e responsáveis por falhas ficam sujeitos às decisões do escritório.

## Entrevistas individuais

| ID e participante | Roteiro | Decisão | Vínculo |
|---|---|---|---|
| INT-07 — Controle documental ou administração | Abra uma pasta de obra. Mostre recebimento, nomenclatura, localização e arquivamento de desenhos, orçamentos, contratos e fotos. Inclua nome duplicado e classificação desconhecida. | Fonte oficial, campos obrigatórios, nomenclatura, duplicidades e migração do histórico. | UC-08, UC-09 |
| INT-08 — Engenharia e destinatário de campo | Siga a revisão de um desenho até sua liberação. Quem recebe, como confere a vigência e o que ocorre quando o campo usa revisão anterior? | Estados da revisão, autoridade, vínculos por versão e notificações. | UC-08 |
| INT-09 — Medição e administração | Abra um pacote montado à mão. De onde vêm os arquivos, como a versão é escolhida e o que impede a emissão? | Primeiro utilitário, entradas, saídas, campos da relação, evidência ausente e revisão antes da emissão. | UC-10 |
| INT-10 — TI e gestão de registros | Mostre desligamento de colaborador, execução interrompida e recuperação de arquivos. Quem pode baixar, arquivar e restaurar? | Escopo das permissões, retenção, metas de restauração, responsáveis por execuções e falhas. | UC-08 a UC-11 |

Use a [ficha de entrevista](04-interviews.md) para registrar respostas e evidências. Anote volume, tempo atual e frequência de erro para priorizar utilitários.

## Casos de uso

### UC-08 — Cadastrar e liberar revisão de arquivo

**Ator:** responsável pelo controle documental, com aprovação de engenharia. **Gatilho:** chegada de arquivo ou revisão. **Pré-condições:** obra existente e permissão de cadastro.

1. Cadastre o arquivo na obra e informe categoria, identificador e revisão.
2. Vincule a versão ao registro correspondente e envie para revisão.
3. O aprovador libera a revisão. O sistema registra a ação e indica a versão vigente.
4. A equipe de campo abre a cópia liberada pela obra ou registro vinculado.

**Exceções:** encaminhar revisões conflitantes para análise e bloquear acesso ou liberação sem permissão.

**Sucesso:** a revisão correta é localizável e versões anteriores e vínculos históricos são preservados. **Vínculos:** ARQ-01 a ARQ-03.

### UC-09 — Conferir a triagem automatizada

**Ator:** responsável pelo controle documental. **Gatilho:** início da triagem de um lote autorizado. **Pré-condições:** arquivos candidatos e regras ativas.

1. O utilitário analisa o lote e sugere tipos, metadados, nomes e destinos.
2. O responsável confere a prévia, resolve ambiguidades e aprova os arquivos elegíveis.
3. O sistema grava os aceitos e apresenta o resultado de cada arquivo.

**Exceções:** manter arquivos inválidos ou ambíguos disponíveis para correção. Mostrar interrupções e evitar duplicidades ao repetir.

**Sucesso:** os arquivos aprovados aparecem na obra certa e a execução explica cada resultado. **Vínculos:** ARQ-01, ARQ-03, AUT-01, AUT-04.

### UC-10 — Gerar pacote documental controlado

**Ator:** controle documental ou revisão de medição. **Gatilho:** entrega aprovada ou fechamento de período. **Pré-condições:** autorização para exportar e regras de liberação definidas.

1. Selecione a obra e a finalidade. Para medição, indique o período.
2. Confira a relação de documentos, revisões e vínculos. Para medição, concilie com os registros oficiais e as evidências do diário.
3. Resolva ausências ou restrições antes de aprovar a geração.
4. Recupere o pacote e a relação de arquivos da execução concluída.

**Exceções:** indicar arquivo ausente, acesso indevido ou revisão ambígua. Preservar as revisões selecionadas se outra versão for liberada durante a geração.

**Sucesso:** o pacote reúne exatamente as revisões aprovadas e mantém referência às entradas. **Vínculos:** ARQ-02, ARQ-03, AUT-02 a AUT-04.

### UC-11 — Restaurar arquivos controlados

**Ator:** operador de TI. **Gatilho:** simulação ou perda de arquivos. **Pré-condições:** cópia aprovada e destino isolado.

1. Restaure arquivos, revisões e metadados.
2. Confira acessos e vínculos históricos com o responsável pelos registros.
3. Registre duração, ponto de restauração e resultados da conciliação.

**Exceções:** manter a recuperação incompleta isolada e informar divergências.

**Sucesso:** arquivos, registros e vínculos conciliam nos limites aprovados. **Vínculo:** ARQ-04.

## Aceitação do piloto

Use arquivos fictícios de duas obras. Autorize o usuário de teste em apenas uma. Nessa obra, prepare um desenho com duas revisões e uma medição oficial com dois anexos de diário.

| Teste | Ação no fluxo real | Observação exigida |
|---|---|---|
| AF-01 · UC-08 | Libere a revisão mais recente. Pesquise por obra e disciplina. Abra a anterior por um registro histórico. Tente acessar sem permissão. | A pesquisa mostra a revisão vigente. O vínculo histórico abre a anterior. Acesso indevido é bloqueado. |
| AF-02 · UC-09 | Envie um arquivo válido, um duplicado e um ambíguo. Interrompa a execução e repita. | O válido entra uma vez. Conflitos aparecem para revisão e originais e histórico permanecem disponíveis. |
| AF-03 · UC-10 | Gere um pacote documental e outro de evidências de um período. Retire um anexo obrigatório dos dados de teste e repita. | As relações conferem com as revisões aprovadas. O pacote incompleto indica a ausência antes da emissão. |
| AF-04 · UC-11 | Restaure a obra de teste em ambiente isolado e abra vínculos atuais e históricos. | Arquivos, versões e referências conciliam nos limites de recuperação. |

A gestão de arquivos integra o escopo de base. A escolha dos utilitários, as regras de aprovação e as metas de recuperação aguardam confirmação dos responsáveis. A execução do piloto está pendente.
