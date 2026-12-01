# Plano de 30 dias – OpenTelemetry

Objetivo: primeira contribuição aceita (PR mergeado) + 3 PRs pequenos + base sólida em observabilidade e GenAI.

## Semana 1 – Fundamentos e ambiente
- [ ] Ler a doc oficial: conceitos (traces, metrics, logs, context propagation, semantic conventions)
- [ ] Entrar no Slack da CNCF (#opentelemetry) e acompanhar o repo no GitHub
- [ ] Ler o CONTRIBUTING.md e o Code of Conduct de `open-telemetry/opentelemetry-collector`
- [ ] Subir lab local: app de exemplo + Collector + Prometheus + Grafana + Jaeger (docker compose)
- [ ] Anotar aprendizados em `notas/`

## Semana 2 – Collector e escolha de alvo
- [ ] Entender a arquitetura do Collector: receivers, processors, exporters, connectors
- [ ] Rodar o Collector local com config própria (otlp -> prometheus/jaeger)
- [ ] Escolher UM repo alvo:
  - `opentelemetry.io` (docs) – mais fácil
  - `opentelemetry-collector-contrib` – muitos componentes, issues `good first issue`
  - `opentelemetry-python` ou `-go` – instrumentação
  - `semantic-conventions` – GenAI, foco em AI Engineer
- [ ] Filtrar issues `good first issue` e `help wanted`; comentar em 2-3 pedindo para pegar

## Semana 3 – Primeiras contribuições
- [ ] PR 1: correção de docs, typo ou exemplo desatualizado
- [ ] PR 2: teste ou pequeno bugfix em um componente do contrib
- [ ] Participar de uma reunião da SIG (calendário público do projeto)
- [ ] Registrar tudo em `contribuicoes/`

## Semana 4 – Foco GenAI e consolidação
- [ ] Estudar as GenAI semantic conventions (spans de LLM, tokens, modelos)
- [ ] Instrumentar uma app simples com chamada a LLM e visualizar traces
- [ ] PR 3: melhoria em doc/exemplo/convention relacionada a GenAI
- [ ] Escrever um post ou README resumindo o lab (portfólio)
- [ ] Definir próximos passos (feature maior ou virar reviewer/approver)

## Dicas
- Comente na issue antes de começar, para evitar trabalho duplicado.
- PRs pequenos e focados são mergeados mais rápido.
- Assine o DCO (`git commit -s`) e assine o CLA da CNCF se pedido.
- Peça feedback cedo; os mantenedores costumam responder em dias.

## Estrutura sugerida em experimentos/
- `lab-collector/` – docker compose com Collector, Prometheus, Grafana e Jaeger
- `lab-genai/` – app com LLM instrumentada
