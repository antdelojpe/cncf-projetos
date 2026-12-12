# Projetos CNCF — Kubernetes, observabilidade e plataformas

Planos, notas e experimentos de estudo e contribuição em projetos da CNCF ligados a Kubernetes, observabilidade e plataformas.

## Foco principal

| Pasta | Projeto | Foco |
|---|---|---|
| 01-kubernetes | Kubernetes | Base de tudo, DRA e GPU |
| 02-opentelemetry | OpenTelemetry | Observabilidade, GenAI conventions |
| 03-argo-gitops | Argo CD / Workflows | GitOps e plataforma |
| 04-prometheus | Prometheus | Métricas, alertas, PromQL, exporters |

## Opcional (depois)

| Pasta | Projeto | Foco |
|---|---|---|
| 05-kserve-kubeflow-opcional | KServe / Kubeflow | MLOps e serving de LLMs |

Cada pasta tem `notas/`, `experimentos/` e `contribuicoes/`.

## Contribuições registradas

- **runtime-conditions-crd:** [PR mergeado](https://github.com/runtimeconditions/runtime-conditions-crd/pull/7) com testes de admissão de CRD em cluster KinD no CI
- **Kubernetes website:** [PR aberto](https://github.com/kubernetes/website/pull/59841) com a localização pt-BR da página de node autoscaling

## Próximos passos

Escolher 1 projeto principal e fazer 3–5 PRs pequenos (docs, testes, bugfix). OpenTelemetry e Prometheus são o foco de estudo em observabilidade até as primeiras contribuições nesses projetos.
