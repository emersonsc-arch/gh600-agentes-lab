# Laboratório de Agentes — GH-600

Estudos e práticas de agentes de IA governados no GitHub, para a certificação GitHub Certified: Agentic AI Developer (GH-600).

## O que há aqui

- Agentes customizados do Copilot em `.github/agents/`, cada um com papel, ferramentas permitidas e limites declarados
- Guardrails: o que o agente faz sozinho, o que exige aprovação humana e o que é proibido
- Ferramentas com permissão mínima, incluindo MCP somente leitura
- Avaliação: casos de teste de acerto, erro e correção

## Princípios

1. Agente propõe, humano aprova o que muda produção.
2. Permissão mínima: leitura por padrão, escrita só com justificativa.
3. Toda ação do agente deixa rastro auditável.
4. Sem dados de clientes, sem segredos, sem código proprietário neste laboratório.

Autor: Emerson Sales — SRE, Cloud, DevOps e Middleware em ambientes de missão crítica.
