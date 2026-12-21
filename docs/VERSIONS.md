# Upstream version report

Generated 2026-12-21 14:34 UTC by `scripts/check-versions.sh --markdown`.
A new chart version becomes a new `applications/<app>/<version>/` directory (`scripts/bump-app.sh`);
the daily workflow opens one pull request per outdated application.

| Application | Catalog | Upstream chart | Upstream app | Status | Source |
|---|---|---|---|---|---|
| argo-cd | 10.20.6 | 10.20.12 | v3.6.6 | outdated :arrow_up: | `oci://ghcr.io/argoproj/argo-helm/argo-cd` |
| argo-events | 2.4.28 | 2.5.0 | v1.9.13 | outdated :arrow_up: | `oci://ghcr.io/argoproj/argo-helm/argo-events` |
| argo-rollouts | 2.43.12 | 2.44.2 | v1.11.0 | outdated :arrow_up: | `oci://ghcr.io/argoproj/argo-helm/argo-rollouts` |
| argo-workflows | 2.0.21 | 2.0.22 | v4.1.7 | outdated :arrow_up: | `oci://ghcr.io/argoproj/argo-helm/argo-workflows` |
| backstage | 2.12.0 | 2.13.0 | 1.55.2 | outdated :arrow_up: | `oci://ghcr.io/backstage/charts/backstage` |
| capsule | 0.15.2 | 0.16.1 | 0.16.1 | outdated :arrow_up: | `oci://ghcr.io/projectcapsule/charts/capsule` |
| cert-manager-approver-policy | 0.29.0 | 0.29.0 | v0.29.0 | up-to-date | `oci://quay.io/jetstack/charts/cert-manager-approver-policy` |
| crossplane | 2.5.0 | 2.5.0 | 2.5.0 | up-to-date | `https://charts.crossplane.io/stable (crossplane, mirrored)` |
| dapr | 1.19.3 | 1.19.3 | 1.19.3 | up-to-date | `https://dapr.github.io/helm-charts (dapr, mirrored)` |
| descheduler | 0.37.0 | 0.37.0 | 0.37.0 | up-to-date | `https://kubernetes-sigs.github.io/descheduler (descheduler, mirrored)` |
| envoy-gateway | 1.10.0 | 1.10.1 | v1.10.1 | outdated :arrow_up: | `oci://docker.io/envoyproxy/gateway-helm` |
| falco | 9.2.2 | 9.2.2 | 0.45.2 | up-to-date | `oci://ghcr.io/falcosecurity/charts/falco` |
| flagger | 1.45.0 | 1.45.0 | 1.45.0 | up-to-date | `oci://ghcr.io/fluxcd/charts/flagger` |
| gitea | 12.7.0 | 12.7.0 | 1.27.0 | up-to-date | `oci://docker.gitea.com/charts/gitea` |
| ingress-nginx | 4.15.1 | 4.15.1 | 1.15.1 | up-to-date | `https://kubernetes.github.io/ingress-nginx (ingress-nginx, mirrored)` |
| jenkins | 5.14.26 | 5.15.20 | 2.580.3 | outdated :arrow_up: | `oci://ghcr.io/jenkinsci/helm-charts/jenkins` |
| k6-operator | 4.7.0 | 4.8.0 | 1.8.0 | outdated :arrow_up: | `oci://ghcr.io/grafana/helm-charts/k6-operator` |
| kafka-ui | 1.6.6 | 1.6.6 | v1.5.1 | up-to-date | `https://ui.charts.kafbat.io (kafka-ui, mirrored)` |
| keda-add-ons-http | 0.16.0 | 0.16.0 | 0.16.0 | up-to-date | `https://kedacore.github.io/charts (keda-add-ons-http, mirrored)` |
| keda | 2.21.1 | 2.21.2 | 2.21.2 | outdated :arrow_up: | `https://kedacore.github.io/charts (keda, mirrored)` |
| keycloak | 7.4.0 | 7.4.1 | 26.8.3 | outdated :arrow_up: | `https://codecentric.github.io/helm-charts (keycloakx, mirrored)` |
| kubescape-operator | 1.42.0 | 1.43.0 | 1.43.0 | outdated :arrow_up: | `https://kubescape.github.io/helm-charts (kubescape-operator, mirrored)` |
| kured | 6.1.0 | 6.1.0 | 1.23.0 | up-to-date | `oci://ghcr.io/kubereboot/charts/kured` |
| kyverno-policies | 3.10.0 | 3.10.0 | v1.20.0 | up-to-date | `oci://ghcr.io/kyverno/charts/kyverno-policies` |
| kyverno | 3.10.0 | 3.10.0 | v1.20.0 | up-to-date | `oci://ghcr.io/kyverno/charts/kyverno` |
| litmus | 3.30.0 | 3.30.0 | 3.30.0 | up-to-date | `oci://ghcr.io/litmuschaos/litmus-helm/litmus` |
| mongodb-community-operator | 0.13.0 | 0.13.0 | 0.13.0 | up-to-date | `https://mongodb.github.io/helm-charts (community-operator, mirrored)` |
| nginx-gateway-fabric | 2.9.2 | 2.9.2 | 2.9.2 | up-to-date | `oci://ghcr.io/nginx/charts/nginx-gateway-fabric` |
| openbao | 0.30.8 | 0.30.9 | v2.7.4 | outdated :arrow_up: | `oci://ghcr.io/openbao/charts/openbao` |
| opentelemetry-collector | 0.184.3 | 0.185.0 | 0.167.0 | outdated :arrow_up: | `oci://ghcr.io/open-telemetry/opentelemetry-helm-charts/opentelemetry-collector` |
| podinfo | 7.0.0 | 7.1.0 | 7.1.0 | outdated :arrow_up: | `oci://ghcr.io/stefanprodan/charts/podinfo` |
| policy-reporter | 3.11.2 | 3.11.2 | 3.11.2 | up-to-date | `oci://ghcr.io/kyverno/charts/policy-reporter` |
| portainer | 245.4.1 | 245.6.0 | ce-latest-ee-2.45.6 | outdated :arrow_up: | `https://portainer.github.io/k8s (portainer, mirrored)` |
| redis-operator | 0.28.0 | 0.28.1 | 0.28.1 | outdated :arrow_up: | `https://ot-container-kit.github.io/helm-charts (redis-operator, mirrored)` |
| reflector | 10.0.81 | 10.0.81 | 10.0.81 | up-to-date | `oci://ghcr.io/emberstack/helm-charts/reflector` |
| sealed-secrets | 2.22.0 | 2.22.0 | 0.41.2 | up-to-date | `https://bitnami.github.io/sealed-secrets (sealed-secrets, mirrored)` |
| strimzi-kafka-operator | 1.3.1 | 1.4.0 | 1.4.0 | outdated :arrow_up: | `oci://quay.io/strimzi-helm/strimzi-kafka-operator` |
| tempo | 1.24.4 | 1.24.4 | 2.9.0 | up-to-date | `oci://ghcr.io/grafana/helm-charts/tempo` |
| tetragon | 1.8.0 | 1.8.0 | 1.8.0 | up-to-date | `https://helm.cilium.io (tetragon, mirrored)` |
| trivy-operator | 0.32.1 | 0.32.1 | 0.30.1 | up-to-date | `oci://ghcr.io/aquasecurity/helm-charts/trivy-operator` |
| trust-manager | 0.26.0 | 0.26.0 | v0.26.0 | up-to-date | `oci://quay.io/jetstack/charts/trust-manager` |
| vcluster | 0.38.0 | 0.38.1 | 0.38.1 | outdated :arrow_up: | `https://charts.loft.sh (vcluster, mirrored)` |
| victoria-logs | 0.13.14 | 0.13.15 | v1.56.0 | outdated :arrow_up: | `oci://ghcr.io/victoriametrics/helm-charts/victoria-logs-single` |

**20 application(s) outdated.**
