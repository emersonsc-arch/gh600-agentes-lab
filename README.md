# Laboratório de Agentes — GH-600

Estudos e práticas de agentes de IA governados no GitHub, para a certificação GitHub Certified: Agentic AI Developer (GH-600).

## O que há aqui

- Agentes customizados do Copilot em `.github/agents/`, cada um com papel, ferramentas permitidas e limites declarados
  - `scrum-master` — coordena os especialistas, planeja a entrega e consolida resultados com evidências
  - `troubleshooting` — diagnóstico com evidência e causa raiz, sem executar mudanças
  - `revisao-mudanca` — checklist e parecer de mudanças
  - `observabilidade` — correlação de logs, métricas e traces, alerta só do suspeito
- Guardrails: o que o agente faz sozinho, o que exige aprovação humana e o que é proibido
- Ferramentas com permissão mínima, incluindo MCP somente leitura
- Avaliação: casos de teste de acerto, erro e correção

## Orquestração no Codespaces

Abra o repositório no GitHub Codespaces, selecione o agente **scrum-master** no Copilot Chat e peça o planejamento da demanda. O Scrum Master quebra em tarefas com dono e critério de aceite, delega aos especialistas, acompanha o quadro (Backlog, A fazer, Fazendo, Revisão, Pronto) e consolida com evidências para aprovação humana.

Passo a passo, exemplo de pedido e matriz de quem faz o quê em [`docs/orquestracao-codespaces.md`](docs/orquestracao-codespaces.md). O ambiente abre com o `.devcontainer/devcontainer.json` (imagem universal do GitHub).

## Princípios

1. Agente propõe, humano aprova o que muda produção.
2. Permissão mínima: leitura por padrão, escrita só com justificativa.
3. Toda ação do agente deixa rastro auditável.
4. Sem dados de clientes, sem segredos, sem código proprietário neste laboratório.

Autor: Emerson Sales — SRE, Cloud, DevOps e Middleware em ambientes de missão crítica.
