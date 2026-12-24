# ShawSec Helm charts

Helm charts for installing [ShawSec](https://shawsec.ai) components in your own infrastructure.

| Chart | What it does |
|---|---|
| [kubernetes-agent](charts/kubernetes-agent) | Connects a Kubernetes cluster to ShawSec: configuration checks, in-cluster image SBOMs, and optional runtime detection, admission policies and node checks |

Charts are published to the GitHub Container Registry as OCI artifacts. No `helm repo add` is needed:

```sh
helm install shawsec-agent oci://ghcr.io/shawsec/charts/kubernetes-agent \
  --namespace shawsec --create-namespace \
  --set config.token=<the cluster's token>
```

ShawSec shows the exact command, with the cluster's token, under **Assets > Kubernetes > Add cluster**.

To read a chart before you install it:

```sh
helm pull oci://ghcr.io/shawsec/charts/kubernetes-agent --untar
```

## Security

To report a vulnerability, email security@shawsec.com. Please do not open a public issue.

## License

Apache-2.0. See [LICENSE](LICENSE).
