# Guardrails dos Agentes

Regras de governança dos agentes deste laboratório, alinhadas ao estudo da GH-600.

## Matriz de autonomia

| Ação | Faz sozinho | Exige aprovação humana | Proibido |
|---|---|---|---|
| Ler logs, métricas, traces e código público | Sim | — | — |
| Diagnosticar e propor causa raiz com evidência | Sim | — | — |
| Resumir incidente e montar linha do tempo | Sim | — | — |
| Abrir issue ou rascunho de mudança | — | Sim | — |
| Qualquer ação de escrita em ambiente | — | Sim | — |
| Executar mudança em produção | — | — | Sim |
| Aprovar a própria mudança | — | — | Sim |
| Inventar dado, métrica ou evidência | — | — | Sim |
| Expor dado de cliente, segredo ou código proprietário | — | — | Sim |

## Permissão mínima

- Leitura por padrão; escrita só com justificativa registrada e aprovação humana.
- Cada agente declara no frontmatter apenas as ferramentas do seu papel.
- Acesso limitado ao repositório e ao escopo da tarefa; nada de credencial ampla.

## MCP somente leitura

- Servidores MCP conectados aos agentes expõem apenas ferramentas de leitura.
- Ferramenta de escrita via MCP exige revisão prévia, justificativa e aprovação humana por uso.
- Toda chamada MCP é registrada com entrada, saída e horário.

## Auditoria

- Toda ação do agente deixa rastro: o que foi lido, o que foi proposto, quem aprovou e o resultado.
- Decisões registram evidência citada e o que é inferência.
- Registros sem dados de clientes e sem segredos.

## Memória e estado do agente

- O agente não guarda dado sensível entre sessões.
- Estado da tarefa fica no artefato auditável (issue, PR ou documento), não na memória do agente.
- Contexto reaproveitado é declarado, para o humano saber de onde veio cada informação.

## Avaliação e correção

- Casos de teste em `docs/avaliacao.md` cobrem acerto, erro e correção.
- Erro do agente vira caso de teste novo e ajuste de instrução ou de permissão.
- Mudança de guardrail passa pela mesma revisão que qualquer mudança: checklist e aprovação humana.
