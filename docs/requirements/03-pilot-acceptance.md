# Roteiro de aceitação do piloto

**Situação:** testes propostos, execução pendente. Use os ambientes previstos para desktop e campo e a matriz de acesso aprovada. Registre revisão, dispositivo, papel, data, evidência e resultado observado.

## Dados fictícios

Crie a Obra A com orçamento de R$ 100.000 e a Obra B para verificar acesso. Vincule um colaborador de campo apenas à Obra A. Use contas distintas para administração e revisão de medição, dados fictícios e fotos de teste.

| Item da Obra A | Orçamento | Avanço acumulado oficial | Valor executado esperado |
|---|---:|---:|---:|
| Fundação | R$ 60.000 | 50,00% | R$ 30.000 |
| Estrutura | R$ 40.000 | 25,00% | R$ 10.000 |
| Total | R$ 100.000 | 40,00% ponderado | R$ 40.000 |

| Caso e vínculo | Ação | Observação esperada |
|---|---|---|
| AT-01 · RF-01 | Cadastre e importe a Obra A. Em outra obra de teste, tente importar código duplicado e valor inválido. | A Obra A tem dois itens e o total esperado. Os erros identificam as linhas e preservam os dados gravados. |
| AT-02 · RF-02, RNF-02 | Abra a Obra A como colaborador. Tente abrir a Obra B pela navegação e por acesso direto. Revogue a permissão e repita. | Acesso legítimo funciona antes da revogação. Acesso restrito é negado. A sessão segue a regra aprovada. |
| AT-03 · RF-03, RF-04 | Planeje os dois serviços no desktop. No aplicativo de campo, abra o dia e envie progresso e uma foto por serviço. | O revisor vê as duas entradas no dia correto e identifica cada serviço e sua foto. |
| AT-04 · RF-05, RF-06 | Tente oficializar com diário aberto e também com papel sem permissão. Como revisor, feche e oficialize os itens. Repita a operação. | Tentativas indevidas preservam a medição. O resultado válido confere com os dados fictícios, mantém a origem e não tem efeito duplicado. |
| AT-05 · RF-05, RF-06 | Corrija a Fundação para 60% pelo procedimento aprovado. Compare histórico e relatório. | O histórico registra valor anterior e justificativa. O novo valor executado é R$ 46.000 e o avanço é 46,00%. |
| AT-06 · RF-07, RNF-01 | Emita o relatório, reinicie o desktop e abra a obra em outro dispositivo autorizado. | O relatório concilia com a medição. Valores, diário e evidências permanecem disponíveis. |
| AT-07 · RF-04, RNF-01 | Interrompa a conexão durante o envio de foto, reconecte e siga a recuperação exibida. | O colaborador vê a situação. A recuperação segue D-03 e preserva um registro completo ou informa a falha. |
| AT-08 · RNF-03 | Restaure a obra em ambiente isolado. | Obra, medições e evidências conciliam dentro dos limites de D-06. |

Execute também AF-01 a AF-04 em [gestão de arquivos e automação](06-files-and-automation.md).

| Caso | Revisão, dispositivo e papel | Esperado e observado | Evidência ou chamado | Resultado e responsável |
|---|---|---|---|---|
| | | | | |

Use **Aprovado**, **Reprovado** ou **Bloqueado**. Registre motivo e previsão de nova execução para bloqueios. O patrocinador e o revisor de engenharia aprovam o piloto após os testes obrigatórios e a definição do tratamento das exceções. Guarde evidências no ambiente restrito do escritório.
