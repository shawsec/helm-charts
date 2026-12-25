# kubernetes-agent

The agent connects a Kubernetes cluster to [ShawSec](https://shawsec.ai). ShawSec checks the cluster's configuration
for security problems and scans the container images it runs for vulnerabilities. The agent runs in the cluster, reads
it, and sends a cleaned snapshot to ShawSec. ShawSec never connects to your cluster and never holds a kubeconfig.

## Install

In ShawSec, open **Assets > Kubernetes > Add cluster** and copy the command it shows:

```sh
helm install shawsec-agent oci://ghcr.io/shawsec/charts/kubernetes-agent \
  --namespace shawsec --create-namespace \
  --set config.token=<the cluster's token>
```

The cluster shows as connected within a minute. The first results arrive a few minutes later.

Each cluster needs its own token. ShawSec locks a token to the first cluster whose agent connects with it (by the
UID of its `kube-system` namespace) and refuses any other cluster. To move the agent to another cluster, make a new
token in ShawSec (the cluster's **Settings > Agent token**).

Uninstall with `helm uninstall shawsec-agent -n shawsec`, then remove the cluster in ShawSec.

## What it can see and send

- **Reads, never Secrets.** Its ClusterRole has `get` and `list` on workloads, pods, services, service accounts,
  namespaces, nodes, RBAC, network policies, ingresses, quotas and admission webhooks. It cannot read **Secrets** or
  **ConfigMaps**. To make SBOMs (below) it may also create and delete its scan Jobs and read their logs; set
  `sbom.enabled=false` to keep it read-only. With node checks on, it may create and delete those Jobs in its own
  namespace.
- **Cleaned before it leaves the cluster.** The snapshot never carries:
  - the values of environment variables. Their names and their references to Secrets stay.
  - flags that look like passwords, tokens or keys. They are masked.
  - `managedFields` and the `last-applied-configuration` annotation.
  - anything in the namespaces you exclude in ShawSec. `kube-system`, `kube-public` and `kube-node-lease` are excluded
    by default.
- **Images:** the agent sends the image references and digests of the running containers and, for each new digest,
  the image's SBOM (its list of packages), never the images themselves. See [Image SBOMs](#image-sboms).
- **Outbound only:** the agent calls the ShawSec API over HTTPS, and nothing calls it. Its NetworkPolicy denies all
  incoming traffic.
- **Hardened pod:** non-root (UID 65532), read-only root filesystem, no capabilities, `RuntimeDefault` seccomp, and
  a `scratch` image with one static binary.

## Image SBOMs

The agent makes the SBOM of each image the cluster runs inside the cluster, so ShawSec scans private images without
holding any registry credentials. For each digest ShawSec has no SBOM of yet, one at a time:

1. The agent finds a running pod that runs that digest and creates a short Job in the pod's namespace, on the pod's
   node, that runs the same image by digest with the pod's own `imagePullSecrets`. The node already has the image,
   and the kubelet pulls it with the secrets the workload already uses. The agent never reads them.
2. An init container from the agent's image copies the agent and [syft](https://github.com/anchore/syft) into an
   empty volume. The image's own command never runs: the Job runs syft over the image's files and prints the SBOM
   to its log.
3. The agent reads the log, deletes the Job, and sends the SBOM. ShawSec scans it for vulnerabilities, as it does
   an SBOM from CI.

The Job mounts nothing from the node and gets no service account token. Every capability is dropped, the root
filesystem is read-only, and the Job has a deadline. On Kubernetes 1.30 and later the chart also installs a
`ValidatingAdmissionPolicy`, so the cluster itself refuses any Job from the agent's service account that is not
such a scan Job, and any delete of a Job the agent did not make.

If a Job cannot run (for example, the namespace's Pod Security level refuses an image that runs as root), ShawSec
shows why on the image. The SBOM is tried again after 6 hours, or when you click **Scan now**.

With `sbom.enabled=false` the agent only reads. ShawSec then pulls the images it can: public images, and images from
registries you have connected.

## Runtime detection

With `runtime.enabled=true` the chart installs [Falco](https://falco.org) (its chart is bundled with this one) on every
node, with the modern eBPF probe: no kernel module. Falco watches what runs in the containers (shells, unexpected
programs, sensitive files read, outbound connections) and writes an alert to its log. The agent reads the Falco pods'
logs every 15 seconds and sends the alerts; nothing listens in the cluster for them. Passwords, tokens and keys on
command lines are masked first.

ShawSec groups the alerts into incidents (one rule on one workload) and notifies you of each new one. Muting a rule,
or making an exception for a namespace, workload or image, is done in ShawSec: nothing is written to the cluster, and
Falco keeps all its rules. The chart adds exceptions only for what container runtimes do themselves on every container
start (`falco.customRules` in the values).

Already run Falco? Leave `runtime.enabled` off and set `runtime.existingFalco.namespace` (and
`runtime.existingFalco.selector` if its pods are not labelled `app.kubernetes.io/name=falco`). Its `json_output` must
be on.

## Node checks

With `benchmarks.enabled=true` the agent checks each node against the CIS Kubernetes Benchmark with
[kube-bench](https://github.com/aquasecurity/kube-bench) (v0.17.0, pinned by digest): two minutes after it starts,
then daily, and when you click **Scan now**. For each node it runs one short Job in its own namespace, on that node.
The Job:

- reads the Kubernetes components' settings from their processes (`hostPID`), and the files it checks from read-only
  mounts of the node's `/etc`, `/var/lib` and `/usr/bin`. The mounts are of type `Directory`, so nothing is ever made
  on the node.
- has no service account token, no host network, no privileges and one capability, `DAC_READ_SEARCH`, to read those
  files. Its NetworkPolicy denies all traffic in and out.
- is held to exactly that by the chart's admission policy: the kube-bench image named in the chart, the kube-bench
  command, the agent's namespace.

The agent reads the Job's log, keeps only the results (command lines masked) and deletes the Job. ShawSec uses them
for the node and control-plane controls on the cluster's **Compliance** tab: kube-bench picks the CIS benchmark for
the cluster's Kubernetes version and distribution, and ShawSec matches its checks to the controls by their text.
On managed clusters (EKS, GKE, AKS) only the worker nodes are visible, so control-plane controls stay "not assessed".

The agent's namespace must allow such pods (Pod Security level `privileged`, as Falco needs too). At most 25 nodes
are checked in a run, control-plane nodes first.

## Admission policies

With `policies.enabled=true` the chart installs [Kyverno](https://kyverno.io) (its chart is bundled with this one), and
the agent applies the Kubernetes Pod Security Standards as Kyverno policies, `baseline` or `restricted`
(`policies.podSecurityStandard`), all in Audit mode: Kyverno reports what fails them and refuses nothing. The agent
sends the policies and Kyverno's reports with each snapshot.

You choose in ShawSec, policy by policy, what to enforce; the agent applies the mode within a minute. It can create
and change only the policies it made, and on them only the mode: on Kubernetes 1.30 and later the chart installs a
`ValidatingAdmissionPolicy` that refuses anything else from the agent.

If Kyverno itself is down, the cluster admits what it would have checked (`kyverno.features.forceFailurePolicyIgnore`),
so an outage of Kyverno never stops your deployments. Once you enforce policies and want them to hold even then, turn
that off and run three admission replicas (`kyverno.admissionController.replicas=3`).

Already run Kyverno? Leave `policies.enabled` off: the agent reads its policies and reports anyway.

To turn either on in an installed agent, keep your settings and pick up the new chart's defaults with Helm 3.14 or later:

```sh
helm upgrade shawsec-agent oci://ghcr.io/shawsec/charts/kubernetes-agent -n shawsec \
  --reset-then-reuse-values --set runtime.enabled=true --set policies.enabled=true
```

## When it sends

The agent sends a heartbeat every minute. It sends a snapshot:

- when it starts;
- when the cluster's configuration or images change (checked every 10 minutes; pod restarts and scaling are not
  changes);
- when you click **Scan now** in ShawSec;
- at least every 6 hours.

If ShawSec is unreachable it backs off, up to 15 minutes between attempts.

## Updates

By default the agent updates itself when ShawSec names a new release. It changes only the image of its own
Deployment, which is the one write its Role allows, and only to an image of `image.repository` given by digest.

If you manage versions yourself (for example with GitOps), set `autoUpdate.enabled=false` and upgrade with
`helm upgrade`.

## Settings

| Value | Default | |
|---|---|---|
| `config.token` | | The cluster's token from ShawSec |
| `config.existingSecret` | | A Secret you manage that holds the token under the key `token`, instead of `config.token` |
| `config.apiUrl` | `https://api.shawsec.ai` | |
| `config.proxy.httpsProxy`, `config.proxy.noProxy` | | Outbound proxy |
| `autoUpdate.enabled` | `true` | |
| `sbom.enabled` | `true` | Make image SBOMs in the cluster (scan Jobs) |
| `sbom.timeoutSeconds` | `900` | How long one SBOM may take |
| `benchmarks.enabled` | `false` | Check the nodes against the CIS Kubernetes Benchmark (kube-bench Jobs) |
| `benchmarks.image`, `.timeoutSeconds` | kube-bench v0.17.0 by digest; `300` | A mirror of the image; how long one node may take |
| `runtime.enabled` | `false` | Install Falco and send its alerts |
| `runtime.existingFalco.namespace`, `.selector` | | Read a Falco you already run |
| `runtime.pollSeconds` | `15` | How often Falco's alerts are read |
| `falco.*` | modern eBPF, JSON output | The Falco chart's values |
| `policies.enabled` | `false` | Install Kyverno and apply the Pod Security policies in Audit mode |
| `policies.podSecurityStandard` | `baseline` | Or `restricted` |
| `kyverno.*` | one admission replica | The Kyverno chart's values |
| `networkPolicy.enabled` | `true` | Deny incoming traffic. Set `networkPolicy.egress.enabled` and `egress.rules` to also limit outgoing traffic |
| `resources` | 50m CPU, 64Mi memory requested; 512Mi limit | |
| `extraEnv`, `extraVolumes`, `extraVolumeMounts` | | For example, a private CA bundle with `SSL_CERT_FILE` |
| `nodeSelector`, `tolerations`, `affinity`, `priorityClassName` | | |

## License

Apache-2.0. See [LICENSE](../../LICENSE).
