# Orquestração no GitHub Codespaces

Como usar o agente Scrum Master para coordenar os especialistas deste laboratório dentro do Codespaces.

## Passo a passo

1. Abra o repositório `gh600-agentes-lab` no GitHub e crie um Codespace (Code → Codespaces → Create codespace). O `.devcontainer/devcontainer.json` prepara o ambiente.
2. No Codespace, abra o Copilot Chat e selecione o agente **scrum-master** (definido em `.github/agents/scrum-master.agent.md`).
3. Peça o planejamento da demanda: objetivo, prazo, risco e critério de aceite.
4. Acompanhe as delegações: o Scrum Master quebra em tarefas com dono e delega a troubleshooting, revisão de mudança e observabilidade.
5. Revise as evidências de cada especialista contra o critério de aceite, separando comprovado de inferido.
6. Aprove, peça correção ou devolva. Escrita e mudança em produção só com aprovação humana.

## Exemplo de pedido completo

> Scrum Master, coordene esta demanda: investigar a lentidão relatada no serviço de exemplo e preparar uma proposta de correção.
>
> - Quebre em tarefas com dono, critério de aceite e ordem.
> - Delegue o diagnóstico ao agente de troubleshooting e a correlação de sinais ao de observabilidade.
> - Envie a proposta de mudança ao agente de revisão, com checklist completo e plano de retorno.
> - Consolide o resultado com evidências, separando comprovado de inferido.
> - Não execute nada em produção e não aprove a própria coordenação: traga para minha aprovação.

## Quem faz o quê

| Papel | Responsabilidade | Não faz |
|---|---|---|
| Scrum Master | Coordena: planeja, delega, acompanha o quadro, consolida com evidências | Executar a análise dos especialistas; aprovar a própria coordenação |
| Troubleshooting | Diagnóstico com evidência e causa raiz | Executar mudança em produção |
| Revisão de mudança | Checklist e parecer da mudança | Aprovar a própria mudança |
| Observabilidade | Correlacionar logs, métricas e traces; alertar o suspeito com contexto | Agir sobre o ambiente |
| Humano | Aprovar, corrigir ou devolver; decidir em conflito ou falta de evidência | — |

## Guardrails

- Quadro: Backlog, A fazer, Fazendo, Revisão, Pronto — tarefa só avança com evidência e critério de aceite cumprido.
- Permissão mínima e ferramentas somente leitura por padrão; MCP somente leitura.
- Decisões, estado e pendências registrados em documento do repositório, sem segredos e sem dados de clientes.
- Conflito entre agentes ou falta de evidência: escalar ao humano.
